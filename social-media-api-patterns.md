# Social Media API Patterns Skill

Expert guidance for integrating social media platforms with n8n workflows. Covers OAuth authentication, API rate limits, webhook handling, and common integration patterns for LinkedIn and Facebook/Instagram.

---

## When to Use This Skill

Use this skill when:
- Connecting n8n workflows to LinkedIn or Facebook/Instagram APIs
- Setting up OAuth authentication for social media platforms
- Handling rate limits and API quotas
- Processing webhooks from social media platforms
- Uploading media (images, videos) to platforms
- Troubleshooting API connection issues

---

## Platform API Overview

### LinkedIn API

| API | Use Case | Auth Required |
|-----|----------|---------------|
| Share API | Post content (text, images, articles) | OAuth 2.0 |
| UGC Post API | Create rich media posts | OAuth 2.0 |
| Profile API | Read user profile data | OAuth 2.0 |
| Organizations API | Manage company pages | OAuth 2.0 + Admin |
| Analytics API | Post and follower analytics | OAuth 2.0 |

**Base URL**: `https://api.linkedin.com/v2/`

### Facebook/Instagram Graph API

| API | Use Case | Auth Required |
|-----|----------|---------------|
| Pages API | Manage Facebook Pages | Page Access Token |
| Instagram Graph API | Business/Creator accounts | Page Access Token |
| Webhooks | Real-time notifications | App Secret |
| Content Publishing | Posts, Stories, Reels | Appropriate permissions |

**Base URLs**:
- Facebook: `https://graph.facebook.com/v18.0/`
- Instagram: `https://graph.facebook.com/v18.0/` (same base)

---

## OAuth Authentication Flows

### LinkedIn OAuth 2.0 Flow

```
Step 1: Redirect user to authorization
GET https://www.linkedin.com/oauth/v2/authorization
  ?response_type=code
  &client_id={your_client_id}
  &redirect_uri={your_redirect_uri}
  &scope=r_liteprofile%20r_emailaddress%20w_member_social

Step 2: Exchange code for access token
POST https://www.linkedin.com/oauth/v2/accessToken
  grant_type=authorization_code
  &code={authorization_code}
  &redirect_uri={your_redirect_uri}
  &client_id={your_client_id}
  &client_secret={your_client_secret}

Step 3: Use access token in requests
Authorization: Bearer {access_token}
```

**Required Scopes:**

| Scope | Access Level |
|-------|-------------|
| `r_liteprofile` | Basic profile info |
| `r_emailaddress` | Email address |
| `w_member_social` | Post on behalf of user |
| `r_organization_social` | Read company page data |
| `w_organization_social` | Post to company pages |
| `rw_organization_admin` | Manage company pages |

### Facebook/Instagram OAuth Flow

```
Step 1: Redirect to Facebook Login
GET https://www.facebook.com/v18.0/dialog/oauth
  ?client_id={app_id}
  &redirect_uri={redirect_uri}
  &scope=pages_manage_posts,pages_read_engagement,instagram_basic,instagram_content_publish

Step 2: Exchange code for user access token
GET https://graph.facebook.com/v18.0/oauth/access_token
  ?client_id={app_id}
  &redirect_uri={redirect_uri}
  &client_secret={app_secret}
  &code={code}

Step 3: Get page access token
GET https://graph.facebook.com/v18.0/me/accounts
  ?access_token={user_access_token}

Step 4: Get long-lived token (optional, recommended)
GET https://graph.facebook.com/v18.0/oauth/access_token
  ?grant_type=fb_exchange_token
  &client_id={app_id}
  &client_secret={app_secret}
  &fb_exchange_token={short_lived_token}
```

**Required Permissions:**

| Permission | Access Level |
|------------|-------------|
| `pages_manage_posts` | Create/edit Page posts |
| `pages_read_engagement` | Read comments, reactions |
| `pages_messaging` | Respond to messages |
| `instagram_basic` | Read IG profile info |
| `instagram_content_publish` | Post to IG |
| `instagram_manage_comments` | Read/respond to IG comments |
| `instagram_manage_insights` | Read IG analytics |

---

## n8n Credential Configuration

### LinkedIn OAuth2 Credentials in n8n

```json
{
  "name": "LinkedIn OAuth2",
  "type": "linkedInOAuth2Api",
  "data": {
    "clientId": "{{$env.LINKEDIN_CLIENT_ID}}",
    "clientSecret": "{{$env.LINKEDIN_CLIENT_SECRET}}",
    "authorizationUrl": "https://www.linkedin.com/oauth/v2/authorization",
    "accessTokenUrl": "https://www.linkedin.com/oauth/v2/accessToken",
    "scope": "r_liteprofile w_member_social"
  }
}
```

### Facebook OAuth2 Credentials in n8n

```json
{
  "name": "Facebook OAuth2",
  "type": "facebookGraphApi",
  "data": {
    "accessToken": "{{$env.FACEBOOK_PAGE_ACCESS_TOKEN}}"
  }
}
```

### HTTP Request with OAuth (Manual)

When using HTTP Request node for custom API calls:

```json
{
  "authentication": "genericCredentialType",
  "genericAuthType": "oAuth2Api",
  "oAuth2Api": {
    "accessToken": "{{$credentials.accessToken}}",
    "tokenType": "Bearer"
  }
}
```

---

## Rate Limits

### LinkedIn API Rate Limits

| Endpoint | Limit | Window |
|----------|-------|--------|
| General API calls | 100 requests | Per day |
| Share API (posts) | 100 posts | Per day per member |
| Organization posts | 100 posts | Per day per org |
| Profile API | 100 requests | Per day |
| Throttled response | 429 Too Many Requests | Retry after header |

**Best Practices:**
- Implement exponential backoff
- Cache profile data locally
- Batch operations when possible
- Monitor `X-Li-Uuid` header for debugging

### Facebook/Instagram API Rate Limits

| Type | Limit | Window |
|------|-------|--------|
| App-level | 200 calls/user/hour | Rolling 1 hour |
| Page-level | Varies by action | Per hour |
| Business Use Case | Higher limits | App review required |
| Publishing (IG) | 25 posts | Per 24 hours |
| Publishing (IG Stories) | 25 stories | Per 24 hours |

**Rate Limit Headers:**
```
x-business-use-case-usage: {"app_id":{"call_count":28,"total_cputime":25,"total_time":30}}
x-app-usage: {"call_count":28,"total_cputime":25,"total_time":30}
```

**Best Practices:**
- Check `x-app-usage` header before each call
- Implement rate limit aware queuing
- Use batch requests when available
- Request higher limits through App Review

---

## Webhook Event Handling

### LinkedIn Webhooks

LinkedIn uses webhook subscriptions for organization events.

**Available Events:**
- `organizationPosts` - New posts on company page
- `organizationMentions` - Company mentioned
- `shares` - Content reshared

**Webhook Payload Structure:**
```json
{
  "hookId": "urn:li:hook:xxx",
  "payload": {
    "activity": "urn:li:activity:xxx",
    "organization": "urn:li:organization:xxx",
    "actorUrn": "urn:li:person:xxx",
    "createdAt": 1609459200000
  }
}
```

**n8n Webhook Node Configuration:**
```json
{
  "name": "LinkedIn Webhook",
  "type": "n8n-nodes-base.webhook",
  "parameters": {
    "httpMethod": "POST",
    "path": "linkedin-events",
    "responseMode": "onReceived",
    "options": {}
  }
}
```

### Facebook/Instagram Webhooks

**Available Webhook Events:**

| Object | Event | Description |
|--------|-------|-------------|
| `page` | `feed` | New posts, comments on Page |
| `page` | `messages` | New Page messages |
| `page` | `mention` | Page mentioned |
| `instagram` | `comments` | New comments on IG posts |
| `instagram` | `mentions` | IG account mentioned |
| `instagram` | `story_insights` | Story viewed |

**Webhook Verification (Required):**
```javascript
// In Code node - verify webhook
const VERIFY_TOKEN = $env.FB_VERIFY_TOKEN;

if ($input.item.json.query['hub.mode'] === 'subscribe' &&
    $input.item.json.query['hub.verify_token'] === VERIFY_TOKEN) {
  return [{
    json: {},
    headers: { 'Content-Type': 'text/plain' },
    body: $input.item.json.query['hub.challenge']
  }];
}
```

**Webhook Payload Structure:**
```json
{
  "object": "instagram",
  "entry": [
    {
      "id": "123456789",
      "time": 1609459200,
      "changes": [
        {
          "field": "comments",
          "value": {
            "from": {
              "id": "987654321",
              "username": "user123"
            },
            "media": {
              "id": "111222333",
              "media_product_type": "FEED"
            },
            "id": "444555666",
            "text": "Great post!"
          }
        }
      ]
    }
  ]
}
```

**n8n Processing Pattern:**
```javascript
// In Code node - parse Facebook webhook
const entries = $input.first().json.entry || [];
const results = [];

for (const entry of entries) {
  for (const change of entry.changes || []) {
    results.push({
      json: {
        eventType: change.field,
        timestamp: entry.time,
        pageId: entry.id,
        data: change.value
      }
    });
  }
}

return results;
```

---

## Common API Patterns

### Pattern 1: Post Text Content to LinkedIn

```javascript
// HTTP Request node configuration
{
  "method": "POST",
  "url": "https://api.linkedin.com/v2/ugcPosts",
  "headers": {
    "Authorization": "Bearer {{$credentials.accessToken}}",
    "Content-Type": "application/json",
    "X-Restli-Protocol-Version": "2.0.0"
  },
  "body": {
    "author": "urn:li:person:{{$json.authorId}}",
    "lifecycleState": "PUBLISHED",
    "specificContent": {
      "com.linkedin.ugc.ShareContent": {
        "shareCommentary": {
          "text": "{{$json.postText}}"
        },
        "shareMediaCategory": "NONE"
      }
    },
    "visibility": {
      "com.linkedin.ugc.MemberNetworkVisibility": "PUBLIC"
    }
  }
}
```

### Pattern 2: Post Image to Instagram

```javascript
// Step 1: Create media container
// HTTP Request node
{
  "method": "POST",
  "url": "https://graph.facebook.com/v18.0/{{$json.igAccountId}}/media",
  "qs": {
    "image_url": "{{$json.imageUrl}}",
    "caption": "{{$json.caption}}",
    "access_token": "{{$credentials.accessToken}}"
  }
}

// Step 2: Publish container (after container is ready)
// Second HTTP Request node
{
  "method": "POST",
  "url": "https://graph.facebook.com/v18.0/{{$json.igAccountId}}/media_publish",
  "qs": {
    "creation_id": "{{$json.containerId}}",
    "access_token": "{{$credentials.accessToken}}"
  }
}
```

### Pattern 3: Post to Facebook Page

```javascript
// HTTP Request node
{
  "method": "POST",
  "url": "https://graph.facebook.com/v18.0/{{$json.pageId}}/feed",
  "body": {
    "message": "{{$json.message}}",
    "link": "{{$json.link}}", // optional
    "access_token": "{{$credentials.pageAccessToken}}"
  }
}
```

### Pattern 4: Get Post Insights (Facebook)

```javascript
// HTTP Request node
{
  "method": "GET",
  "url": "https://graph.facebook.com/v18.0/{{$json.postId}}/insights",
  "qs": {
    "metric": "post_impressions,post_engagements,post_reactions_by_type_total",
    "access_token": "{{$credentials.accessToken}}"
  }
}
```

### Pattern 5: Get Instagram Comments

```javascript
// HTTP Request node
{
  "method": "GET",
  "url": "https://graph.facebook.com/v18.0/{{$json.mediaId}}/comments",
  "qs": {
    "fields": "id,text,username,timestamp,like_count,replies{id,text,username}",
    "access_token": "{{$credentials.accessToken}}"
  }
}
```

---

## Media Upload Patterns

### LinkedIn Image Upload (2-Step Process)

```javascript
// Step 1: Register upload
{
  "method": "POST",
  "url": "https://api.linkedin.com/v2/assets?action=registerUpload",
  "headers": {
    "Authorization": "Bearer {{$credentials.accessToken}}",
    "Content-Type": "application/json"
  },
  "body": {
    "registerUploadRequest": {
      "recipes": ["urn:li:digitalmediaRecipe:feedshare-image"],
      "owner": "urn:li:person:{{$json.authorId}}",
      "serviceRelationships": [{
        "relationshipType": "OWNER",
        "identifier": "urn:li:userGeneratedContent"
      }]
    }
  }
}

// Step 2: Upload binary to returned URL
// Use HTTP Request with binary body

// Step 3: Use asset URN in post
{
  "specificContent": {
    "com.linkedin.ugc.ShareContent": {
      "shareCommentary": { "text": "Check this out!" },
      "shareMediaCategory": "IMAGE",
      "media": [{
        "status": "READY",
        "media": "{{$json.assetUrn}}"
      }]
    }
  }
}
```

### Instagram Media Upload Requirements

| Media Type | Format | Size Limit | Aspect Ratio |
|------------|--------|------------|--------------|
| Image | JPEG, PNG | 8MB | 4:5 to 1.91:1 |
| Video | MP4, MOV | 100MB | 4:5 to 16:9 |
| Carousel | Mixed | 8MB/image | Consistent |
| Reels | MP4 | 1GB | 9:16 |
| Stories | Image/Video | 8MB/100MB | 9:16 |

**Image URL Requirements:**
- Must be publicly accessible HTTPS URL
- No authentication required
- Recommend using cloud storage (S3, GCS, Cloudinary)

---

## Error Handling

### Common LinkedIn API Errors

| Error Code | Meaning | Solution |
|------------|---------|----------|
| 401 | Invalid/expired token | Refresh OAuth token |
| 403 | Permission denied | Check scopes, request access |
| 429 | Rate limit exceeded | Implement backoff, reduce calls |
| 400 | Invalid request | Check URN format, required fields |

### Common Facebook API Errors

| Error Code | Meaning | Solution |
|------------|---------|----------|
| 190 | Invalid access token | Refresh token, check expiry |
| 100 | Invalid parameter | Check field names, formats |
| 200 | Permissions error | Request additional permissions |
| 368 | Temporarily blocked | Wait, reduce frequency |
| 506 | Duplicate post | Change content or wait |

### n8n Error Handling Pattern

```javascript
// In Code node after HTTP Request
const response = $input.first().json;

if (response.error) {
  const errorCode = response.error.code;
  const errorMessage = response.error.message;

  // Handle specific errors
  if (errorCode === 190) {
    // Token expired - trigger refresh workflow
    return [{
      json: {
        action: 'refresh_token',
        originalRequest: $input.first().json
      }
    }];
  }

  if (errorCode === 429 || errorCode === 368) {
    // Rate limited - add to retry queue
    return [{
      json: {
        action: 'retry_later',
        retryAfter: 3600, // 1 hour
        originalRequest: $input.first().json
      }
    }];
  }

  // Log other errors
  throw new Error(`API Error ${errorCode}: ${errorMessage}`);
}

return $input.all();
```

---

## Workflow Architecture Patterns

### Scheduled Posting Workflow

```
Schedule Trigger (cron)
    ↓
Get Posts from Queue (Airtable/Sheets)
    ↓
Filter: Ready to Post?
    ↓
[Split by Platform]
    ↓                    ↓
LinkedIn Branch     Instagram Branch
    ↓                    ↓
Format for LinkedIn  Create Media Container
    ↓                    ↓
Post via API         Wait for Processing
    ↓                    ↓
Log Result           Publish Media
    ↓                    ↓
Update Queue Status  Log Result
                         ↓
                     Update Queue Status
```

### Engagement Monitoring Workflow

```
Webhook Trigger (Facebook/Instagram events)
    ↓
Verify Webhook Signature
    ↓
Parse Event Payload
    ↓
[Switch by Event Type]
    ↓                    ↓                ↓
Comment Event       Mention Event    Message Event
    ↓                    ↓                ↓
Get Full Comment    Get Mention Context  Get Message
    ↓                    ↓                ↓
Sentiment Analysis  Sentiment Analysis   Route by Type
    ↓                    ↓                ↓
[IF Negative]       Log & Notify        Auto-Reply or
Escalate to Human                       Route to Human
    ↓
Send Slack Alert
```

### Cross-Platform Publishing Workflow

```
Webhook/Manual Trigger (new content)
    ↓
Get Content Details
    ↓
[Parallel Branches]
    ↓                    ↓                    ↓
LinkedIn Adapter    Instagram Adapter    Facebook Adapter
    ↓                    ↓                    ↓
Resize Images      Resize Images        Resize Images
Format Caption     Format Caption       Format Message
Add Hashtags (3-5) Add Hashtags (5-15)  Add Hashtags (1-3)
    ↓                    ↓                    ↓
Post to LinkedIn   Upload & Publish     Post to Page
    ↓                    ↓                    ↓
[Merge Results]
    ↓
Log All Results
    ↓
Send Success Notification
```

---

## Quick Reference: API Endpoints

### LinkedIn Essential Endpoints

```
# Get profile
GET /v2/me

# Post text content
POST /v2/ugcPosts

# Post with image (3-step)
POST /v2/assets?action=registerUpload  (1. register)
PUT {uploadUrl}                         (2. upload binary)
POST /v2/ugcPosts                       (3. create post)

# Get organization
GET /v2/organizations/{id}

# Get post analytics
GET /v2/organizationalEntityShareStatistics?q=organizationalEntity&organizationalEntity={orgUrn}
```

### Facebook/Instagram Essential Endpoints

```
# Get pages (after OAuth)
GET /me/accounts

# Post to Facebook Page
POST /{page-id}/feed

# Get Instagram Business Account
GET /{page-id}?fields=instagram_business_account

# Post image to Instagram (2-step)
POST /{ig-user-id}/media?image_url={url}&caption={text}  (1. create container)
POST /{ig-user-id}/media_publish?creation_id={id}        (2. publish)

# Post carousel to Instagram (3-step)
POST /{ig-user-id}/media?media_type=CAROUSEL&children=...  (1. create container)
POST /{ig-user-id}/media?is_carousel_item=true...          (2. create items)
POST /{ig-user-id}/media_publish?creation_id={id}          (3. publish)

# Get comments
GET /{media-id}/comments

# Reply to comment
POST /{comment-id}/replies
```

---

## Troubleshooting Checklist

### Connection Issues
- [ ] Access token not expired
- [ ] Correct API version in URL
- [ ] Required permissions granted
- [ ] App in Live mode (Facebook)
- [ ] Business verification complete (if required)

### Posting Issues
- [ ] Content meets platform requirements
- [ ] Media URLs publicly accessible (HTTPS)
- [ ] Not hitting rate limits
- [ ] Correct URN/ID format
- [ ] No duplicate content (Facebook 506 error)

### Webhook Issues
- [ ] Verify token matches configuration
- [ ] Webhook URL publicly accessible
- [ ] SSL certificate valid
- [ ] Correct event subscriptions
- [ ] App has webhook permissions

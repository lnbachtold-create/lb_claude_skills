---
name: n8n-sticky-notes-organization
description: Organize and document n8n workflows for visual clarity. Use when adding documentation to workflows, aligning nodes into clean rows, organizing nodes into logical sections, implementing color-coded groupings, or asking about workflow organization best practices.
---

# n8n Workflow Organization & Documentation

Add sticky notes to n8n workflows so any developer can understand how they work at a glance.

---

## MANDATORY EXECUTION ALGORITHM

**You MUST follow these steps IN ORDER. Do not skip any step.**

### Step 1: Analyze Workflow
```
1. Get workflow JSON (use n8n_get_workflow)
2. List ALL nodes with their positions [x, y]
3. Identify the trigger node(s)
4. Map the data flow from trigger to output
```

### Step 2: Group Nodes into Sections
```
1. Identify logical groups (trigger, input, processing, AI, output, etc.)
2. For each group, record:
   - Section name
   - List of node names in this section
   - All node positions
```

### Step 3: Calculate Section Label Bounds
```
For each section:
  leftmost_x = MIN(all node X positions in section)
  topmost_y = MIN(all node Y positions in section)
  rightmost_x = MAX(all node X positions in section)
  bottom_y = MAX(all node Y positions in section)

  sticky_x = leftmost_x - 60
  sticky_y = topmost_y - 60
  sticky_width = (rightmost_x - leftmost_x) + 240
  sticky_height = (bottom_y - topmost_y) + 180
```

### Step 4: Check for Overlaps Between Sections
```
For each pair of section labels (A, B):
  A_right = A.x + A.width
  B_right = B.x + B.width
  A_bottom = A.y + A.height
  B_bottom = B.y + B.height

  IF (A.x < B_right AND A_right > B.x AND A.y < B_bottom AND A_bottom > B.y):
    OVERLAP DETECTED - shift the rightmost section right by: overlap_amount + 40px
```

### Step 5: Position Documentation Note
```
leftmost_section_x = MIN(all section label X positions)
topmost_section_y = MIN(all section label Y positions)

doc_note_width = 640
doc_note_height = 800 (adjust based on content)
doc_note_x = leftmost_section_x - doc_note_width - 80
doc_note_y = topmost_section_y
```

### Step 6: Verify No Overlaps (REQUIRED)
```
Check documentation note against ALL section labels:
  doc_right = doc_note_x + doc_note_width

  FOR EACH section_label:
    gap = section_label.x - doc_right
    IF gap < 80: ERROR - recalculate doc_note_x
```

### Step 7: Generate Sticky Note JSON
```
1. Create documentation note JSON
2. Create section label JSON for each section
3. Use n8n_update_partial_workflow to add all sticky notes
```

---

## CRITICAL RULES (NEVER VIOLATE)

| # | Rule | Consequence if Violated |
|---|------|------------------------|
| 1 | Documentation note MUST be to the LEFT of ALL section labels | Overlaps with workflow |
| 2 | Minimum 80px gap between doc note and nearest section | Visual collision |
| 3 | Minimum 40px gap between adjacent section labels | Sections touch/overlap |
| 4 | Section labels MUST encompass ALL nodes in that section | Nodes outside their group |
| 5 | All section labels use simple content: `## Section Name` only | Cluttered appearance |
| 6 | Adjacent sections MUST use different colors | Can't distinguish sections |
| 7 | Run overlap check on EVERY pair of sticky notes | Overlapping notes |

---

## QUICK REFERENCE

### Default Sizes
| Element | Width | Height |
|---------|-------|--------|
| Documentation Note | 640px | 700-1000px |
| Single Node Section | 220px | 220px |
| 2-3 Node Section | 400-500px | 220px |
| Large Section (4+ nodes) | 600-1000px | 220-300px |

### Color Codes
| Color | Value | Use For |
|-------|-------|---------|
| Purple | `7` | Triggers |
| Pink | `2` | Input/Collection |
| Green | `5` | AI/Analysis |
| Blue | `6` | Processing/Writing |
| Orange | `3` | Routing/Transform |
| Yellow | `4` | Branches/Files |
| Default | (none) | Documentation Note |

### Required Gaps
| Between | Minimum Gap |
|---------|-------------|
| Doc Note ↔ Any Section | 80px |
| Section ↔ Section | 40px |
| Node ↔ Section Edge | 60px (padding) |

### Position Formulas
```javascript
// Section label position (behind nodes)
stickyX = leftmostNodeX - 60
stickyY = topmostNodeY - 60
stickyWidth = (rightmostNodeX - leftmostNodeX) + 240
stickyHeight = (bottomNodeY - topmostNodeY) + 180

// Documentation note position (far left)
docX = leftmostSectionX - docWidth - 80
docY = topmostSectionY
```

---

## ANTI-PATTERNS (DON'T DO THIS)

### Bad: Documentation Note Mixed with Sections
```
WRONG:
[Section A] [Documentation] [Section B] [Section C]

CORRECT:
[Documentation] [Section A] [Section B] [Section C]
```

### Bad: Overlapping Sections
```
WRONG:
Section A: [100, 200] 400x220 → ends at X=500
Section B: [480, 200] 400x220 → starts at X=480
Gap = 480 - 500 = -20px (OVERLAP!)

CORRECT:
Section A: [100, 200] 400x220 → ends at X=500
Section B: [540, 200] 400x220 → starts at X=540
Gap = 540 - 500 = 40px ✓
```

### Bad: Detailed Section Labels
```
WRONG:
{
  "content": "## Data Processing\nThis section handles all the data transformation including parsing, validation, and formatting..."
}

CORRECT:
{
  "content": "## Data Processing"
}
```

### Bad: Same Color for Adjacent Sections
```
WRONG:
[Trigger color:5] [Processing color:5] [Output color:5]

CORRECT:
[Trigger color:7] [Processing color:5] [Output color:3]
```

### Bad: Nodes Outside Section Bounds
```
WRONG:
Section sticky: [100, 200] 300x220
Node inside section: [450, 250]  ← Node at X=450 is outside sticky (100+300=400)

CORRECT:
Section sticky: [100, 200] 420x220  ← Width expanded to contain node
Node inside section: [450, 250]  ← Node at X=450 is inside (100+420=520)
```

---

## PRE-FLIGHT CHECKLIST (Before Adding Sticky Notes)

Run this BEFORE generating any sticky note JSON:

- [ ] I have the complete workflow JSON
- [ ] I have listed ALL nodes with their [x, y] positions
- [ ] I have grouped nodes into logical sections
- [ ] I have calculated bounds for EACH section label
- [ ] I have checked EVERY pair of sections for overlaps
- [ ] I have calculated documentation note position relative to leftmost section
- [ ] Documentation note X is LEFT of (leftmost_section_x - 80)

---

## POST-FLIGHT CHECKLIST (After Generating JSON)

Run this AFTER generating sticky note JSON, BEFORE calling the API:

- [ ] Documentation note is far left of ALL section labels
- [ ] Gap between doc note and nearest section is >= 80px
- [ ] Gap between adjacent section labels is >= 40px
- [ ] Each section label encompasses ALL its nodes
- [ ] Adjacent sections use DIFFERENT colors
- [ ] Section labels contain ONLY `## Section Name`
- [ ] Documentation note has: Purpose, Data Flow, Key Details, Design Decisions

---

## DOCUMENTATION NOTE TEMPLATE

```markdown
# [Workflow Name] - How It Works
**Purpose:** [One sentence - what does this workflow do?]

## Data Flow
1. **[Trigger]** - [what starts the workflow]
2. **[Step 2]** - [what happens next]
3. **[Step 3]** - [processing/transformation]
4. **[Output]** - [final result]

## Key Details
- [Important technical detail]
- [Data format or constraint]
- [Rate limit or timing info]

## Design Decisions
- **Why [choice]?** [reasoning]
- **Why [pattern]?** [benefit]

## Notes for Developers
- [Where to find config]
- [Common customization]
```

---

## JSON TEMPLATES

### Documentation Note
```json
{
  "parameters": {
    "content": "# Workflow Name - How It Works\n**Purpose:** Description here.\n\n## Data Flow\n1. **Trigger** - starts the workflow\n2. **Process** - transforms data\n3. **Output** - sends result\n\n## Key Details\n- Detail one\n- Detail two\n\n## Design Decisions\n- **Why X?** Because Y\n\n## Notes for Developers\n- Config location",
    "height": 800,
    "width": 640
  },
  "name": "Workflow Documentation",
  "type": "n8n-nodes-base.stickyNote",
  "position": [-800, -100],
  "typeVersion": 1
}
```

### Section Label
```json
{
  "parameters": {
    "content": "## Section Name",
    "height": 220,
    "width": 400,
    "color": 5
  },
  "name": "Section Name",
  "type": "n8n-nodes-base.stickyNote",
  "position": [100, -100],
  "typeVersion": 1
}
```

---

## MCP CALL EXAMPLE

```javascript
n8n_update_partial_workflow({
  id: "workflow-id",
  intent: "Add documentation and section labels",
  operations: [
    {
      type: "addNode",
      node: {
        type: "n8n-nodes-base.stickyNote",
        name: "Workflow Documentation",
        position: [-800, -100],
        parameters: {
          content: "# Workflow - How It Works\n**Purpose:** ...",
          height: 800,
          width: 640
        }
      }
    },
    {
      type: "addNode",
      node: {
        type: "n8n-nodes-base.stickyNote",
        name: "Trigger Section",
        position: [100, -100],
        parameters: {
          content: "## Trigger",
          height: 220,
          width: 220,
          color: 7
        }
      }
    }
  ]
})
```

---

## OVERLAP DETECTION FUNCTION

Use this exact logic to check for overlaps:

```javascript
function checkOverlap(noteA, noteB) {
  const aRight = noteA.x + noteA.width;
  const bRight = noteB.x + noteB.width;
  const aBottom = noteA.y + noteA.height;
  const bBottom = noteB.y + noteB.height;

  const overlaps = (
    noteA.x < bRight &&
    aRight > noteB.x &&
    noteA.y < bBottom &&
    aBottom > noteB.y
  );

  if (overlaps) {
    // Calculate how much to shift noteB (assuming it's to the right)
    const shiftNeeded = aRight - noteB.x + 40; // 40px gap
    return { overlaps: true, shiftNeeded };
  }

  return { overlaps: false };
}

function calculateGap(noteA, noteB) {
  // Assuming noteB is to the right of noteA
  const aRight = noteA.x + noteA.width;
  return noteB.x - aRight;
}
```

---

## COMPLETE WORKFLOW EXAMPLE

**Scenario:** Document a workflow with 3 sections: Trigger (1 node), Processing (3 nodes), Output (2 nodes)

### Step 1: Analyze
```
Nodes:
- Schedule Trigger: [200, 300]
- HTTP Request: [500, 300]
- Set Node: [700, 300]
- Code Node: [900, 300]
- Slack: [1200, 300]
- Gmail: [1200, 500]
```

### Step 2: Group
```
Section 1 "Trigger": [Schedule Trigger]
Section 2 "Processing": [HTTP Request, Set Node, Code Node]
Section 3 "Output": [Slack, Gmail]
```

### Step 3: Calculate Bounds
```
Trigger Section:
  sticky_x = 200 - 60 = 140
  sticky_y = 300 - 60 = 240
  sticky_width = (200 - 200) + 240 = 240
  sticky_height = (300 - 300) + 180 = 180
  Result: [140, 240] 240x180

Processing Section:
  sticky_x = 500 - 60 = 440
  sticky_y = 300 - 60 = 240
  sticky_width = (900 - 500) + 240 = 640
  sticky_height = (300 - 300) + 180 = 180
  Result: [440, 240] 640x180

Output Section:
  sticky_x = 1200 - 60 = 1140
  sticky_y = 300 - 60 = 240
  sticky_width = (1200 - 1200) + 240 = 240
  sticky_height = (500 - 300) + 180 = 380
  Result: [1140, 240] 240x380
```

### Step 4: Check Overlaps
```
Trigger [140-380] vs Processing [440-1080]: Gap = 440-380 = 60px ✓
Processing [440-1080] vs Output [1140-1380]: Gap = 1140-1080 = 60px ✓
No overlaps detected.
```

### Step 5: Position Doc Note
```
leftmost_section_x = 140
doc_width = 640
doc_x = 140 - 640 - 80 = -580
doc_y = 240
Result: [-580, 240] 640x800
```

### Step 6: Verify
```
Doc note right edge: -580 + 640 = 60
Nearest section left edge: 140
Gap: 140 - 60 = 80px ✓
```

### Step 7: Final JSON
```json
{
  "operations": [
    {
      "type": "addNode",
      "node": {
        "type": "n8n-nodes-base.stickyNote",
        "name": "Workflow Documentation",
        "position": [-580, 240],
        "parameters": {
          "content": "# Data Pipeline - How It Works\n**Purpose:** Fetches data from API and sends notifications.\n\n## Data Flow\n1. **Schedule Trigger** - Runs every hour\n2. **HTTP Request** - Fetches data from API\n3. **Set Node** - Extracts relevant fields\n4. **Code Node** - Formats message\n5. **Slack/Gmail** - Sends notifications\n\n## Key Details\n- API rate limit: 100/hour\n- Dual notification channels\n\n## Design Decisions\n- **Why dual output?** Redundancy for critical alerts\n\n## Notes for Developers\n- API key in HTTP Request credentials",
          "height": 800,
          "width": 640
        }
      }
    },
    {
      "type": "addNode",
      "node": {
        "type": "n8n-nodes-base.stickyNote",
        "name": "Trigger Section",
        "position": [140, 240],
        "parameters": { "content": "## Trigger", "height": 180, "width": 240, "color": 7 }
      }
    },
    {
      "type": "addNode",
      "node": {
        "type": "n8n-nodes-base.stickyNote",
        "name": "Processing Section",
        "position": [440, 240],
        "parameters": { "content": "## Processing", "height": 180, "width": 640, "color": 6 }
      }
    },
    {
      "type": "addNode",
      "node": {
        "type": "n8n-nodes-base.stickyNote",
        "name": "Output Section",
        "position": [1140, 240],
        "parameters": { "content": "## Output", "height": 380, "width": 240, "color": 3 }
      }
    }
  ]
}
```

---

## SUMMARY

1. **Follow the 7-step algorithm** - Every time, in order
2. **Check EVERY pair** for overlaps - No exceptions
3. **Doc note goes FAR LEFT** - Always, with 80px gap
4. **Section labels are SIMPLE** - Just `## Name`
5. **Use the checklists** - Pre-flight and post-flight
6. **Different colors for adjacent sections** - Always

**If you skip any step, the result will be incorrect.**

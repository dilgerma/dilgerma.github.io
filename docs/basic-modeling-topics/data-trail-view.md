---
layout: docs
title: Data Trail View - Event Modeling Toolkit for Miro
description: "Data Trail allows you to quickly find out where information originates. Trace data as it flows through screens, commands, and events."
---

<div class="info-box">
  This page describes features of the <strong>Event Modeling Toolkit</strong> for <b>Miro</b>. If you want AI enabled modeling without paying for a Miro License, checkout <a href="https://app.eventmodelers.ai">https://app.eventmodelers.ai</a>
</div>

# Data Trail View

Data Trail allows you to quickly find out where information originates. Trace data as it flows through screens, commands, and events.

![Data Trail View]({{ '/assets/images/tutorial/model_view/106.png' | relative_url }})

## Using the Data Trail View

### Steps to Trace Data

**2+3) Select an attribute in an Event**
- Click on any event in your model
- Select a specific attribute you want to trace
- Example: Select "description" in "ItemAdded" event

**4) View the Data Trail**
- See the complete trail of that attribute
- In this case: "description" in "Item added" originates from a screen
- Passed through the "Add Item" Command
- Finally stored in the "Item added" Event

### Example Flow

```
User Input (Screen)
    ↓
"description" field
    ↓
Add Item Command
    ↓
description attribute
    ↓
ItemAdded Event
    ↓
description stored
```

## Next Steps

- [Aggregate View](/docs/basic-modeling-topics/aggregate-view/) - View aggregates and events
- [Context View](/docs/basic-modeling-topics/context-view/) - Navigate context hierarchies
- [Advanced Modeling](/docs/advanced-modeling/) - Advanced techniques
- [Event Modeling](/docs/event-modeling/) - Core event modeling concepts

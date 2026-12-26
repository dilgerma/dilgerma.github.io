---
layout: docs
title: Spec View - Event Modeling Toolkit for Miro
description: "Use this View to define Given / When / Thens in the Scenario Editor."
---

<div class="info-box">
  This page describes features of the <strong>Event Modeling Toolkit</strong> for <b>Miro</b>. If you want AI enabled modeling without paying for a Miro License, checkout <a href="https://app.eventmodelers.ai">https://app.eventmodelers.ai</a>
</div>

# Spec View

Use this View to define Given / When / Thens in the Scenario Editor.
You need to select a slice first.

![Spec View]({{ '/assets/images/tutorial/spec_view/500.png' | relative_url }})

**Key Features:**

1. **Slice Title**
2. **[Select Given / When / Then and then just select the elements in the model]({{ '/assets/images/tutorial/spec_view/501.png' | relative_url }})**
3. **Provide an additional description** for the test cases, business rules covered in the specification for example.

## Vertical Specifications

For Given / Thens ( Specifications for Read Models - leaving out the When Part ), you can also provide so-called Vertical Specifications.

![Vertical Specification]({{ '/assets/images/tutorial/spec_view/502.png' | relative_url }})

1. **Selected Event as GIVEN**
2. **Selected Read Model as THEN**
3. **Added Steps in the Vertical Specification**
4. **Apply the current Given / Then as new Vertical Specification Step**

## Example Data

After placing the Specification, you can select the elements and provide example data.

![Example Data]({{ '/assets/images/tutorial/spec_view/504.png' | relative_url }})

## Expecting Errors

THEN can also be an error state, if you truly want to show that a certain path is not possible ( guarded by Business Rules )

In this case for the, just record an expected error with an additional description.

![Vertical Specification]({{ '/assets/images/tutorial/spec_view/spec01.png' | relative_url }})

1) Provide an error description

2) Record the Error in THEN

![Vertical Specification]({{ '/assets/images/tutorial/spec_view/spec02.png' | relative_url }})

This scenario clearly explains when the system will reject a certain command.


## Next Steps

- [Slice View](/docs/basic-modeling-topics/slice-view/) - Create and manage slices
- [Data View](/docs/basic-modeling-topics/data-view/) - Edit element schemas and configurations
- [Elements View](/docs/basic-modeling-topics/elements-view/) - Working with elements

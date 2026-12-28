---
layout: docs
title: "What is Event Modeling? The Complete Guide"
description: "Event Modeling is a visual method for designing information systems on a timeline. Learn the building blocks, the 4 patterns and the workshop, with an example."
keywords: event modeling, what is event modeling, event modeling patterns, event modeling example, event modeling workshop, event modeling vs event storming, event sourcing, CQRS
author: Martin Dilger
featured_image: /assets/images/blog/event-modeling-banner.png
redirect_from:
  - /docs/blog/documenting-software-with-event-modeling/
  - /docs/blog/documenting-software-event-modeling/
---

<div class="blog-post" markdown="1">

  <div class="blog-post-header">
    <h1>What is Event Modeling? The Complete Guide</h1>
    <p class="blog-post-subtitle">The building blocks, the four patterns, a worked example, and how to run your first workshop.</p>
    <div class="blog-post-meta">
      <span>12 min read</span>
      <span>Event Modeling</span>
      <span>By Martin Dilger</span>
    </div>
  </div>

  <div class="blog-post-content" markdown="1">

**Event Modeling is a visual method for designing and documenting information systems. It shows how a system behaves as a timeline, read from left to right: what users see, what they ask the system to do (commands), what happened as a result (events), and what information the system shows them next (read models).**

The result is one diagram that business people and developers can both read. It serves as the specification, the documentation and the work plan at the same time.

The method was created by Adam Dymitruk, who described it in 2019 in [What is Event Modeling?](https://eventmodeling.org/posts/what-is-event-modeling/). I personally think it is one of the most important tools we have for developing complex software systems. Why? Because it's so _simple_ and yet it works.

**In this guide**

* TOC
{:toc}

## Why Use Event Modeling?

Most software projects don't struggle because of the code. They struggle because the people involved have different pictures of the system in their heads, and nobody notices until something is already built.

An event model makes that picture visible before development starts. With it you get:

- **A shared understanding** of how the software, and the business, works
- **Documentation you write before development**, not after
- **Faster onboarding**, because new people can read the whole system from left to right
- **All business rules in one place**, next to the step they belong to
- **Natural work packages**, because the model divides into small, independent slices
- **Precise context for AI coding agents**, which can build slice by slice instead of guessing

## The Building Blocks of Event Modeling

Every piece of software follows the same simple pattern:

**Action => Business Logic => Reaction**

Event Modeling describes this with just five elements.

| Element | Color | What it means | Example |
|---|---|---|---|
| **Event** | Orange | Something that happened in the system | Product Added to Cart |
| **Command** | Blue | Something we want to happen in the system | Add Product to Cart |
| **Read Model** | Green | Making sense of what happened | Shopping Cart |
| **Screen** | White | How users see information and make things happen | Product Page |
| **Automation** | Gear | The system reacting without a human | Send a reminder |

### Events

Events are facts. They already happened, so they can't be rejected or undone, and we always name them in the past tense: _Order Placed_, _Payment Received_, _Customer Registered_.

An event is a business fact, not a technical one. "Row inserted" is not an event anybody in the business would recognize.

### Commands

A command is an intent. It asks the system to change something, and the system can accept or reject it. Changes in the system only occur through commands. If a command succeeds, it produces one or more events.

### Read Models

Read models are built from events and answer a specific question, such as "What is in my cart right now?" They provide the data for a screen or an automation. The process of building a read model from events is often called a _projection_.

### Screens

Screens are rough wireframes, hand-drawn or from a tool like Figma. They are deliberately simple. The point is to see which data a user needs and what they can do with it, not to discuss button colors.

### Automations

The gear marks the places where the system itself reads information and issues the next command, with no user involved.

## The 4 Patterns of Event Modeling

Here is what makes the method so easy to learn: every step in a model is built from one of only four patterns.

<div class="blog-post-image">
  <img src="{{ '/assets/images/cheatsheet/legend-elements-patterns.png' | relative_url }}" alt="The 5 elements and 4 patterns of Event Modeling: State Change, State View, Automation and Translation">
  <p class="image-caption">The 5 elements and 4 patterns of Event Modeling</p>
</div>

### 1. State Change

**Screen → Command → Event**

A user does something, and the system records what changed. This is the write side of your system. _Example: the customer clicks "Add to Cart", and Product Added to Cart is recorded._

### 2. State View

**Event → Read Model → Screen**

Events are turned into information somebody can use. This is the read side. No command is involved. _Example: the cart page shows all products currently in the cart._

### 3. Automation

**Event → Read Model → Automation → Command → Event**

The system reacts to itself. An automation watches a read model, a kind of to-do list, and issues a command for each open item. _Example: a reminder is sent three days before a trial ends._

### 4. Translation

**External Event → Read Model → Automation → Command → Event**

This has the same shape as an automation, but the information comes from another system. We translate it into our own language so that the other system's model doesn't leak into ours. _Example: a payment provider reports a transaction, and we record Order Paid._

You'll find all four patterns, the rules and the typical anti-patterns on our free [Event Modeling Cheat Sheet]({{ '/cheatsheet' | relative_url }}).

## An Event Modeling Example: The Shopping Cart

Let's model a small part of an online shop, step by step.

**1. The customer adds a product to the cart.** The command is _Add Product to Cart_.

<div class="blog-post-image">
  <img src="{{ '/assets/images/blog/event-modeling-command.png' | relative_url }}" alt="Command: Add Product to Cart">
</div>

The system processes this command. It checks whether the product exists, whether we sell it and whether it's available. How this is implemented doesn't matter here. Microservices, a monolith or serverless functions: the process is always the same.

**2. The system records the fact.** Only if the command succeeds do we model the event _Product Added to Cart_.

<div class="blog-post-image">
  <img src="{{ '/assets/images/blog/event-modeling-event.png' | relative_url }}" alt="Event: Product Added to Cart">
</div>

**3. The customer sees the cart.** For this we need a read model.

<div class="blog-post-image">
  <img src="{{ '/assets/images/blog/event-modeling-readmodel.png' | relative_url }}" alt="Read model for the shopping cart">
</div>

The read model is calculated from the events. Say two products were added and one was removed:

<div class="blog-post-image">
  <img src="{{ '/assets/images/blog/event-modeling-events2.png' | relative_url }}" alt="Two Product Added events followed by one Product Removed event">
</div>

The cart now shows exactly one product.

**4. We put everything on the timeline.** An event model shows time, so we can always read it from left to right. Arrows never go back.

<div class="blog-post-image">
  <img src="{{ '/assets/images/blog/event-modeling-timeline.png' | relative_url }}" alt="Event model of the shopping cart as a timeline">
</div>

**5. We add the screens.** Now everybody in the room can follow the story.

<div class="blog-post-image">
  <img src="{{ '/assets/images/blog/event-modeling-ui.png' | relative_url }}" alt="Event model with user interface mockups">
</div>

**6. We arrange the events in swimlanes.** Each lane shows which team or system owns the events. This gives you first hints at the boundaries in your system, known as _Bounded Contexts_ in Domain-Driven Design.

<div class="blog-post-image">
  <img src="{{ '/assets/images/blog/event-modeling-lanes.png' | relative_url }}" alt="Events arranged in swimlanes by owner">
</div>

## Slices: From Model to Work Packages

Cut the model vertically and you get _slices_. A slice is one small, complete piece of functionality that can be specified, built and tested on its own.

<div class="blog-post-image">
  <img src="{{ '/assets/images/blog/event-modeling-slice.png' | relative_url }}" alt="Event model divided into three vertical slices">
</div>

This is where the model turns into a plan. Slices can become your user stories, and because they are similar in size and structure, you can plan with them. More on that in [Reliably planning software with slices]({{ '/docs/blog/planning-software-slices' | relative_url }}).

Slices are also a very good unit of work for AI agents, because each one contains the data, the behavior and the rules needed to build it. Read [how Event Modeling became the perfect AI enabler]({{ '/docs/blog/ai-event-modeling-enabler' | relative_url }}).

## Describing Business Rules with Given-When-Then

Business rules live right below the slice they belong to, written as **Given-When-Then** scenarios:

- **Given** these events already happened
- **When** this command is submitted
- **Then** this event is recorded, or this error is returned

Here is the rule that a cart can hold a maximum of three products:

<div class="blog-post-image">
  <img src="{{ '/assets/images/blog/event-modeling-policies.png' | relative_url }}" alt="Given-When-Then scenario: a cart can only hold three products">
</div>

Business people can check these scenarios, and developers can turn them directly into automated tests. For more examples, see [Describing Business Rules with Given/When/Then]({{ '/docs/blog/eventmodeling-with-given-when-then' | relative_url }}).

## How to Run an Event Modeling Workshop

You build an event model together, with business and engineering in the same (virtual) room. We run it in six steps:

1. **Brainstorming:** Collect all events. Ask "What happened?" and don't worry about the order.
2. **The Plot:** Arrange the events on a timeline. What is the first event? What is the last?
3. **Storyboarding:** Sketch the screens above the events.
4. **Input / Output:** Add commands and read models, and connect them.
5. **Swimlanes:** Clarify which team or system owns which events.
6. **Scenarios:** Write down the business rules as Given-When-Then.

Adam Dymitruk's original article counts seven steps, because it treats inputs and outputs separately. The content is the same.

At the end, check the model for **information completeness**: every field on a screen must come from an event, and every field in an event must come from somewhere. If you can't trace a field back to its origin, you've found a gap, and you've found it before writing any code.

The best start is one real process from your own business, not your entire system.

## Event Modeling vs. Event Storming

The two are often confused, because both use sticky notes and both start with events. Event Storming was invented by Alberto Brandolini in the context of Domain-Driven Design. It's a workshop to quickly find out what is happening in a domain. Event Modeling goes on to describe precisely how a system should work.

| | Event Storming | Event Modeling |
|---|---|---|
| **Main question** | What is happening in our domain? | How exactly does our system work, step by step? |
| **Focus** | Exploring and discovering | Designing and specifying |
| **Typical result** | Shared insight, open questions, candidate boundaries | A blueprint with screens, data and business rules |
| **Screens and data fields** | Usually not the focus | Central part of the model |
| **Next step** | Decide what to look at in more detail | Build slice by slice |

They work well together. Use Event Storming if you first need to explore a large, unknown domain. Use Event Modeling when you want to specify what you are going to build. You don't need one to do the other: an event model also starts with a brainstorming of events.

## Event Modeling, Event Sourcing and CQRS

These terms often appear together, but they are different things:

- **Event Modeling** is a way to _design_ and describe a system.
- **Event Sourcing** is a way to _store_ data, as a sequence of events instead of only the current state.
- **CQRS** (Command Query Responsibility Segregation) is a way to _structure_ software by separating writes from reads.

An event model maps very naturally to Event Sourcing and CQRS, and these concepts mesh seamlessly. But you don't need them. You can implement an event model with a classic relational database too. If you want to know when Event Sourcing is a good fit, read [When Event Sourcing Doesn't Make Sense]({{ '/docs/blog/event-sourcing-when-not-to' | relative_url }}) or our [Event Sourcing FAQ]({{ '/docs/eventsourcing-faq' | relative_url }}).

## Event Modeling Tools

To learn the method, sticky notes on a wall or any digital whiteboard will do. General whiteboards don't know what a command or an event is, though, so they can't check your model or generate anything from it.

That's why we built **EM-Studio**, our tool made for Event Modeling. Teams model together on one board, and AI agents build the slices from it. See [how it works]({{ '/docs/how-it-works' | relative_url }}).

## Frequently Asked Questions

### Is Event Modeling only for event-driven systems?

No. It describes what a system does, not how it is built. You can use it for a monolith with a relational database just as well as for event-driven microservices.

### Who should take part in an Event Modeling workshop?

The people who know the business process and the people who will build the software. No technical knowledge is needed to read an event model.

### Can I use Event Modeling for existing systems?

Yes. Modeling a legacy system is a very good way to understand what it really does before you change it. See [Documenting Legacy Systems with Event Modeling]({{ '/docs/blog/documenting-legacy-systems-event-modeling' | relative_url }}).

### Is Event Modeling just waterfall?

No. You model one process, build it slice by slice and adjust the model as you learn. I wrote about this in [Event Modeling isn't Waterfall]({{ '/docs/blog/event-modeling-isnt-waterfall' | relative_url }}).

### When is Event Modeling not a good fit?

For purely computational tasks such as image processing, or for simple data entry without business rules, it adds little.

### How do I learn Event Modeling?

Start with the free [Event Modeling Tutorial]({{ '/docs/event-modeling-tutorial' | relative_url }}), keep the [Cheat Sheet]({{ '/cheatsheet' | relative_url }}) next to you and model one small process you know well. For more depth, there is [the Event Modeling book]({{ '/eventmodeling-book' | relative_url }}). You'll find more answers in the [Event Modeling FAQ]({{ '/docs/eventmodeling-faq' | relative_url }}).

---

<div class="course-cta" markdown="1">
### Ready to Put This Into Practice?
{:.no_toc}

Start modeling your own system today with **EM-Studio**.

[Start Modeling for Free →](https://app.eventmodelers.ai){:target="_blank" .cta-button}
</div>

<div class="course-cta" markdown="1">
### Hands-On Event Modeling Workshop
{:.no_toc}

[Learn More →](https://nebulit.de/en/hands-on-event-modeling){:.cta-button}
</div>

<div class="course-cta" markdown="1">
### Book a Call Today
{:.no_toc}

Want to talk through how Event Modeling could work for your team or project? Let's have a quick, no-pressure conversation.

[Book a Call Today →](https://tidycal.com/1gj56y6/15-minute-meeting){:.cta-button}
</div>

  </div>
</div>

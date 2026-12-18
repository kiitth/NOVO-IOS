# NOVO IOS — Inventory Ordering System

> A browser-based inventory management prototype that helps dialysis facility staff track supplies, identify shortages, and prepare inventory orders with less repetitive work.

**Partner:** Novo Dialysis (Jamaica and Flatlands)  
**Partner roles:** Nick — Jamaica inventory support; Jonathan — Flatlands operations/inventory partner  
**Team:** Keith Mora  
**Course:** CMP 464/343 Product 2  
**Last updated:** December 18, 2026  
**Live demo:** Local prototype; see Demo section

---

## 1. About the Partner

Novo Dialysis operates outpatient dialysis facilities. Each location needs dependable supplies, such as dialyzers, bloodlines, saline, and Bibags, to support scheduled treatments.

The work involves physically counting supplies, recording quantities, estimating upcoming usage, preparing vendor orders, and checking deliveries.

This project focuses on Novo Dialysis Jamaica and Novo Dialysis Flatlands. Nick supports the inventory process at Jamaica, including covering responsibilities when the main inventory coordinator is unavailable. Jonathan is the partner for Flatlands, where inventory procedures need to work just as reliably but reflect that facility's own products.

The goal is to make inventory management easier to maintain, easier to hand off, and more useful for both facilities without forcing them to carry identical product lists.

---

## 2. Discovery Log

*The notes below summarize operational discussions and feedback shared during the project. Exact conversation dates, formats, and direct quotations have not yet been confirmed, so feedback is paraphrased.*

### Conversation #1 — Nick, Jamaica Inventory Support

**Date and format:** Not recorded

**Their goals:**
- Keep Jamaica's inventory accurate and organized.
- Make daily inventory checks easier.
- Maintain a consistent process when Keith is absent.
- Prevent shortages of important dialysis supplies.

**How the work happens today:**

I normally oversee inventory at Jamaica, including counting supplies, calculating upcoming needs, and preparing orders. Nick helps support these responsibilities, especially when I am unavailable.

Having a consistent inventory tracking system allows both of us to stay informed about the current stock and what needs attention.

**Pain points:**
- Reviewing long inventory lists takes time.
- Manual calculations can be repetitive.
- Inventory records need frequent updates.
- Handoffs become harder when information is not organized.

Specific time and cost measurements have not yet been collected.

**Tools they use now:** Physical counts, inventory spreadsheets, and vendor ordering procedures.

**What they wish existed:** A more streamlined, user-friendly way to check important supplies without needing to go through every product every time.

**Feedback (paraphrased):** Sometimes staff only need to check high-priority supplies rather than complete an entire inventory count.

### Conversation #2 — Jonathan, Flatlands Operations/Inventory Partner

**Date and format:** Not recorded

**Their goals:**
- Have a reliable inventory management process at Flatlands.
- Track products specifically used at Flatlands.
- Keep inventory accurate without unnecessary entries.
- Use the same useful features as Jamaica while maintaining independent stock records.

**How the work happens today:**

Flatlands manages its own inventory and supply requirements. Although both locations provide dialysis treatments, they do not always use the same products.

This means simply copying Jamaica's inventory list to Flatlands would not work efficiently.

**Pain points:**
- Some supplies are common at one facility but not the other.
- Identical inventory lists can create unnecessary entries.
- Staff may spend time reviewing products they do not use.
- Each facility needs independent stock quantities and minimum requirements.

Specific time and cost measurements have not yet been collected.

**Tools they use now:** Physical counts, facility inventory records, and ordering procedures.

**What they wish existed:** A customizable inventory list for each facility that can draw products from a shared catalog without forcing both locations to carry identical supplies.

**Feedback (paraphrased):** Not every supply used at Jamaica is used at Flatlands, so the inventory lists should not be identical.

**Discovery takeaway:** A shared inventory process does not necessarily mean identical inventory. At Jamaica, the main priority is consistent inventory management and easier handoffs. At Flatlands, the priority is having a reliable system that reflects the facility's own products.

Both locations need accurate records, straightforward ordering support, and a system that is easy to use.

---

## 3. Workflow Map (Today)

```mermaid
flowchart TD
  A["Physically count supplies"] --> B["Record quantities 🔁"]
  B --> C["Review full inventory list 🔴"]
  C --> D["Compare stock with upcoming treatments 🔁"]
  D --> E{"Enough stock?"}
  E -->|Yes| F["Continue monitoring"]
  E -->|No| G["Calculate order amounts ❌"]
  G --> H["Prepare vendor order"]
  H --> I["Receive and check delivery"]
  I --> J["Update inventory records 🔁"]
  F --> A
  J --> A
```

**🔴 Slow:** Reviewing every product when only a few high-priority supplies need attention.

**🔁 Repetitive:** Re-entering inventory counts and recalculating supply requirements.

**❌ Error-prone:** Manually converting units into cases or confusing inventory between facilities.

**🕳️ Falls through the cracks:** Handoffs and location-specific items can be missed when records are not consistently maintained.

---

## 4. Problem Statement

> **When** dialysis facility staff complete inventory checks or prepare supply orders, **the operations team struggles to** quickly review important stock and maintain accurate, location-specific inventory records.
>
> **This costs them** additional time spent reviewing unnecessary products, repeating calculations, and confirming quantities. The exact time impact still needs to be measured.
>
> **This happens because** much of the process depends on physical counts, manual records, and inventory lists that do not always reflect each facility's needs.
>
> **Right now they** rely on inventory spreadsheets and manual checks, **but** reviewing full lists is time-consuming, and handing off responsibilities can become difficult.

**They'll know this is solved when:** Staff can complete a focused inventory check, identify low-stock supplies, and review the correct inventory for Jamaica or Flatlands without sorting through products that their facility does not use.

**Measurement plan:** Compare the time needed for a full inventory count versus a focused count, record unnecessary entries, and evaluate whether staff can prepare accurate supply orders with fewer corrections.

---

## 5. Existing vs Desired Solutions

| Area | Today (Existing) | Desired | Gap |
|---|---|---|---|
| Inventory check-in | Review many items manually | Full or focused high-priority check | Too much work for quick reviews |
| Facility product lists | Lists can be duplicated or maintained separately | Each facility selects the products it carries | Identical lists include irrelevant items |
| Inventory handoff | Coworkers depend on updated records | Clear records that another employee can follow | Difficulty maintaining continuity |
| Shortage planning | Manual usage and case calculations | Visible low-stock information and estimates | Repetitive calculations |
| Deliveries | Receive items and update records | Track orders and record actual deliveries | Updates may be delayed or missed |

**Solution type:** Custom web application prototype.

Generic spreadsheets are useful for recording quantities, but dialysis inventory involves specific case sizes, loose units, different facility needs, and repeated ordering calculations.

A tailored application can reduce these steps and make information easier to review.

---

## 6. Features & Benefits

| Feature | Benefit for the Partner | MVP or Later? |
|---|---|---|
| Facility-separated inventory | Jamaica and Flatlands have independent stock quantities | MVP |
| Inventory editing and daily check-in | Makes stock counts easier to record | MVP |
| Minimum stock and forecasting | Helps identify supplies needing attention | MVP |
| Quick Check-In | Allows staff to check selected important products | Later |
| Customizable facility product lists | Prevents irrelevant supplies from appearing | Later / refinement |
| Shared product catalog | Reuses product definitions without combining physical stock | Prototype / in progress |
| Orders and Deliveries | Connects ordering and inventory updates | Prototype / in progress |
| Shared online database | Allows multiple computers to access synchronized inventory | Later |
| Vendor ordering integration | Reduces manual vendor submissions | Later |

### MVP — Three Main Features

1. Separate inventory records for Jamaica and Flatlands.
2. Inventory editing and daily check-in.
3. Low-stock alerts and supply forecasting.

### Later

- Quick Check-In for high-priority supplies.
- Customizable product lists for each facility.
- Shared online database and employee accounts.
- Improved ordering and delivery tracking.
- Automatic vendor ordering integration.

### Not Doing

- Patient medical records.
- Dialysis treatment management.
- Clinical decisions.
- Automatic purchases from vendors.
- Replacing existing medical record systems.

---

## 7. Tech Stack & Architecture

### Surface

**Surface:** Web application.

**Why:** Inventory work is typically performed on a computer. A browser-based interface makes it easier for staff to review quantities, enter counts, and organize supplies without learning complicated software.

### Stack

| Piece | Choice | Why |
|---|---|---|
| Front end / interface | HTML and CSS | Builds pages, forms, and visual layout |
| Application logic | JavaScript | Handles calculations, check-ins, and ordering |
| Data | Browser localStorage | Stores prototype inventory records |
| Outside services / APIs | None currently | Keeps the prototype standalone |
| Hosting | VS Code Live Server | Local development and demonstration |
| Version control | Git and GitHub | Tracks and organizes code changes |

### Architecture

```mermaid
flowchart LR
  U["Staff enters inventory count"] --> UI["NOVO IOS Web Interface"]
  UI --> JS["JavaScript Inventory Logic"]
  JS <--> LS[("Browser localStorage")]
  JS --> A["Stock Alerts and Forecasts"]
  JS --> O["Orders and Receiving Records"]
```

**Current limitation:** The prototype uses browser localStorage. This means an inventory update made on one computer does not automatically appear on another computer.

A future version would need a shared database and appropriate user permissions for employees at Jamaica and Flatlands to access synchronized records.

---

## 8. Solution Brief (For the Partner)

### The Problem We Heard

Inventory checks can take too long when staff have to go through the entire list, even if they only need to check important supplies.

Jamaica and Flatlands also have different supply requirements, so having identical inventory lists would make the process less efficient.

### What We're Building

NOVO IOS is a website that organizes medical inventory, records stock quantities, identifies shortages, and helps staff plan orders.

The system keeps facility inventory separate and is being improved to support faster check-ins and customizable product lists.

### How It Will Help

The goal is to reduce unnecessary counting, repetitive calculations, and confusion between facility stock records.

It should also make it easier for another employee to take over inventory responsibilities when someone is unavailable.

Specific time savings have not yet been measured.

### What You'll Need to Do

Staff will still physically count supplies and enter accurate quantities.

The system organizes this information and helps identify which products need attention.

### What It Won't Do Yet

The current prototype does not automatically synchronize across computers, place real vendor orders, or manage patient clinical information.

---

## 9. Demo

**Project:** NOVO IOS — Inventory Ordering System

**Demo type:** Local working prototype.

### How to Run the Prototype

1. Open the project folder in Visual Studio Code.
2. Start Live Server and open `index.html`.
3. Select Jamaica and review its inventory.
4. Enter a sample stock count.
5. Review the low-stock alerts.
6. Switch to Flatlands to demonstrate separate stock quantities.
7. Open Forecasting to show inventory planning.
8. Open Orders & Deliveries to demonstrate order creation and receiving.

The demonstration highlights how inventory can be managed separately for both facilities and how the system helps staff monitor supplies and prepare orders.

---

## 10. Partner Feedback

**Date and format:** Not recorded in the project notes.

### Feedback on Usability

One of the main suggestions was to make the inventory system more streamlined and user-friendly.

My partner explained that going through the entire inventory list can become time-consuming, especially when staff only want to record important supplies.

Sometimes employees mainly want to check items such as dialyzers, bloodlines, Bibags, and saline rather than recount every product.

### Feedback From Flatlands

Another concern was that Jamaica and Flatlands do not always use the same supplies.

Some products are commonly used at one facility but may not be needed at the other.

Automatically copying every inventory product into both facilities would create unnecessary entries and make daily checks less efficient.

### What Worked

The system offers a more organized way to review inventory quantities and maintain consistent stock records.

It also supports separate inventory tracking for Jamaica and Flatlands.

### What Didn't Work or Was Confusing

- Full inventory check-ins can be repetitive.
- Reviewing unnecessary products wastes time.
- Identical product lists do not work for both facilities.
- Staff need a quicker way to update important supplies.

### What They'd Want Next

**Quick Check-In:** An option to select only important products for a quick inventory count. Products not selected should remain unchanged.

**Customizable Facility Inventory:** Each facility should choose which products appear in its inventory list.

A shared catalog can contain available products without automatically placing every product at every facility.

**Shared Access:** Eventually, employees should be able to access updated inventory information from different computers.

### How This Changed the Project

This feedback helped me understand that developing useful software means considering how employees actually use it during their workday.

A system can have many features, but it still needs to be convenient and easy to navigate.

I began focusing more on simplifying inventory check-ins and supporting the different needs of each facility.

### Testing Still Needed

Nick and Jonathan should test the complete and focused inventory workflows.

Their feedback can help determine whether these improvements reduce the time needed to record and review supplies.

---

## 11. Team

**Solo project:** Keith Mora

| Teammate | What I Did |
|---|---|
| Keith Mora | Partner discovery, workflow mapping, feature planning, interface development, inventory calculations, and prototype testing |

Nick and Jonathan are operational partners who contributed requirements and feedback. They are not student teammates.

---

## 12. What We Learned

Building NOVO IOS taught me that creating a working website does not automatically mean the website is useful for everyone.

At first, I focused mostly on organizing inventory quantities and calculating shortages. As I worked on the project and considered feedback from Nick and Jonathan, I realized the system needed to be more flexible.

At Jamaica, I wanted Nick to be able to take over inventory responsibilities whenever I was unavailable. This meant the system needed to be easy to understand and maintain.

At Flatlands, I learned that both facilities do not always use the same products. Having identical inventory lists would only create unnecessary work.

Another important lesson came from the feedback about daily check-ins. Going through an entire inventory list may be thorough, but it is not always practical during a busy workday.

This made me think about adding a Quick Check-In feature that lets staff focus on important supplies without having to count everything.

I developed the prototype using HTML, CSS, JavaScript, Visual Studio Code, Live Server, and GitHub.

I also used AI to help understand code, troubleshoot errors, and develop features.

However, I learned that AI-generated code is not always perfect. For example, I encountered an issue where my ordering script was calling a function that was missing from my inventory script.

Fixing this helped me understand why testing and keeping project files compatible are important.

I also learned about the limitations of using browser localStorage. It works for demonstrating the project, but it does not allow different employees to automatically share updated inventory across multiple computers.

If I continued improving NOVO IOS, I would focus on adding a shared database, improving inventory check-ins, allowing facilities to customize product lists, and testing the system directly with staff.

Overall, this project taught me that the most important part of software development is understanding the people who will use the system and building something that makes their work easier.

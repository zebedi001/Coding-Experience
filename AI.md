# Coding-Experience (Supplier CRUD) — AI Development Log

This document records AI-assisted technical discussions, development decisions and verification activities. Entries reflect the development status at the time of each discussion.

## AI Development Log — 13 November 2026

### Supplier search code review

ChatGPT reviewed the supplied code, including `App.py`. The indentation and function structure in `searchsup.py` were correct, and the PostgreSQL query used an appropriate approach for case-insensitive partial searches.

| File | Assessment |
| --- | --- |
| `searchsup.py` | Function structure and indentation correct |
| `search_supplier.html` | Minor template corrections required |
| `script_supplier.js` | Navigation logic correct |
| `sidebar_supplier.html` | Search button matches JavaScript |
| `supplierdb.py` | Missing `supplier_name` argument |
| `mainsup.py` | Missing argument in search wrapper |
| `App.py` | Search route unfinished; unnecessary placeholder function |

### Observations

- `searchsup.py` returns two values, `rows` and `message`. This design should be preserved.
- In `search_supplier.html`, remove the full stop immediately after `{% if rows %}` to prevent it appearing on the page. The search button label, Submit Id, should reflect searching by name instead.
- In `App.py`, the search route calls the database without providing the supplier name. The additional `get_search_supplier_record()` placeholder at lines 252–254 was identified as unnecessary.
- Existing Add, Amend and Delete routes should remain unchanged.

### Proposed correction — supplierdb.py

Change the function signature from:

```python
def get_search_supplier():
```

to:

```python
def get_search_supplier(supplier_name):
```

Replace:

```python
rows = get_search_supplier_record(cursor)
```

with:

```python
rows, message = get_search_supplier_record(cursor, supplier_name)
```

Change `return rows` to `return rows, message` within `get_search_supplier()` only. The Account Details and Address Details return statements should remain unchanged.

This allows `supplierdb.py` to pass the entered supplier name to the search function and return both the matching records and any message.

The proposed next steps were to correct `App.py` and then the HTML template, working incrementally without disrupting existing functionality.

---

## AI Development Log — 14 November 2026

**Project:** Coding-Experience (Supplier CRUD)  
**Development environment:** Python, Flask, Jinja2, PostgreSQL, HTML, CSS, JavaScript  

---

### 1. Development Overview

Development discussions focused on improving the existing supplier management interface, reducing duplicated HTML, refining supplier search functionality and planning a more efficient navigation workflow.

The main objectives were:

- Maintain existing working supplier CRUD functionality.
- Improve the consistency of sidebar navigation.
- Reduce duplicated code through reusable templates.
- Confirm that supplier searches retrieve the correct PostgreSQL records.
- Extend search results with additional supplier information.
- Provide direct access to existing Add, Amend and Delete functionality.
- Avoid unnecessary files, routes and duplicated logic.

The emphasis was on improving the existing implementation rather than introducing new features outside the existing project scope.

### 2. Sidebar Integration and Code Reuse

#### Work completed

The shared sidebar component was incorporated into relevant HTML templates using the Jinja2 directive:

`{% include "sidebar_controls.html" %}`

This allows multiple pages to reference a common sidebar implementation.

The developer confirmed that the sidebar was displaying across the relevant pages.

#### Benefits

- Reduced repeated HTML markup.
- Centralised shared navigation code.
- Improved consistency across templates.
- Simplified future maintenance.
- Reduced the likelihood of inconsistent sidebar behaviour.

An approximate 50% reduction in duplicated code was discussed. This was an informal estimate, not a measured code comparison.

#### Learning outcome

The discussion reinforced the **DRY (Don't Repeat Yourself)** principle.

Jinja2 template includes provide a practical way to separate reusable interface components from individual page content.

### 3. Supplier Search Functionality

#### Working functionality

The existing supplier search was confirmed to retrieve matching records from PostgreSQL.

Previously demonstrated examples included:

| Search input | Matching supplier | Supplier ID |
| ------------ | ----------------- | ----------- |
| Jack         | Jack's Carpenters | 8           |
| Tom          | Tom's Engineering | 7           |

The results displayed supplier identification, account and contact information.

The developer confirmed that the search was functional but required tidying.

#### Planned improvements

The presentation should be improved without rewriting the working database search.

Areas identified for attention included:

- Search result layout and spacing.
- Supplier information presentation.
- Navigation from search results.
- Display of additional supplier address details.
- Consistent positioning relative to the sidebar.

No changes to the search SQL were confirmed during this discussion.

### 4. Supplier Address Information

The developer proposed incorporating supplier address information into the search interface.

The purpose is to provide sufficient information to identify the correct supplier before making changes.

The intended details include:

- Supplier ID and name.
- Account number and payment terms.
- Contact information.
- Full address and postcode.
- Supplier active/inactive status.
- Creation and last-updated timestamps, where appropriate.

The precise fields and layout still require confirmation against the existing query and template.

#### Design consideration

The interface should remain readable and responsive rather than becoming an excessively wide results table.

### 5. Supplier Hyperlink and 404 Error

An existing supplier-name hyperlink attempted to navigate to:

`/supplier_details/7`

The destination returned HTTP 404 Not Found.

This indicated that the requested URL was not being served by an appropriate Flask route.

#### Options discussed

Initially, creating a separate Supplier Details page was considered.

The developer subsequently preferred keeping the supplier information and management options within the existing search interface.

#### Agreed direction

Avoid introducing an additional Supplier Details template unless it proves necessary.

Inspect the existing hyperlink in `search_supplier.html` and verify the corresponding routes in `App.py`.

Resolve the broken navigation while preserving the working supplier search.

### 6. Supplier Management Workflow

The developer proposed extending the search interface so that users could verify a supplier's details and then select an appropriate management action.

The agreed workflow is:

1. Enter a complete or partial supplier name.
2. Retrieve matching suppliers.
3. Select and inspect the required supplier.
4. Verify account, contact and address information.
5. Choose Add New, Amend, Delete or Search Again.

This approach combines supplier identification and management navigation in one interface.

#### Four agreed actions

**Add New**

Navigate to the existing Add Supplier form to create a separate supplier record.

**Amend**

Navigate to the existing Amend Supplier functionality, passing the selected supplier's database ID.

**Delete**

Navigate to the existing Delete Supplier process, passing the selected supplier's database ID and retaining explicit deletion confirmation.

**Search Again**

Allow the user to perform another supplier search.

The developer specifically requested that the four actions appear directly underneath the supplier details.

### 7. Transparent Navigation Buttons

The developer selected a simple design using four transparent buttons rather than a separate management menu.

The buttons should be visually consistent with the existing interface.

Desired characteristics:

- Transparent backgrounds.
- Clear labels.
- Subtle hover styling.
- Appropriate spacing.
- Responsive layout.
- Direct links to existing functionality.

The intention is to improve usability without significantly increasing implementation complexity.

### 8. JavaScript Versus HTML and Jinja2

#### Initial proposal

The possibility of creating a new JavaScript file was discussed:

`search_supplier_options.js`

The developer questioned whether a separate JavaScript file was necessary for the four navigation actions.

#### Technical discussion

It was established that straightforward page navigation does not require JavaScript.

HTML anchor elements provide navigation using the `href` attribute.

Jinja2's `url_for()` generates URLs associated with Flask endpoints.

Flask then processes requests through the corresponding Python route functions.

#### Responsibilities

| Technology | Responsibility                                     |
| ---------- | -------------------------------------------------- |
| HTML       | Defines links and page structure                   |
| CSS        | Controls appearance and hover effects              |
| Jinja2     | Generates dynamic URLs and renders template values |
| Flask      | Routes requests to Python functions                |
| JavaScript | Not required for these navigation links            |

#### Learning outcome

The developer distinguished between client-side JavaScript and server-rendered HTML containing Jinja2 expressions.

A Jinja2 expression inside an HTML `href` attribute does not make the link JavaScript.

This discussion led to a simpler implementation decision.

### 9. Final File Structure Decision

The developer explicitly decided to keep the navigation implementation within the existing `search_supplier.html` template.

#### `search_supplier.html`

Will contain:

- Existing search interface.
- Supplier results and selected supplier details.
- Four HTML navigation links.
- Jinja2 `url_for()` expressions.
- Necessary transparent button styling.

#### `App.py`

Existing Flask routes will be reused.

Actual endpoint names and parameter requirements must be checked before writing the links.

#### `searchsup.py`

Existing working PostgreSQL search functionality should be preserved.

#### `search_supplier_options.js`

Will not be created because the proposed navigation does not require JavaScript.

#### Additional Supplier Details template

Not currently required under the preferred design.

### 10. Reusing Existing CRUD Functionality

The developer's preferred approach avoids duplicating the existing supplier management logic.

Existing Add, Amend and Delete routes and functions should continue to handle their respective operations.

The search interface should provide navigation to those functions rather than implement the operations independently.

This offers several advantages:

- Smaller codebase.
- Reduced maintenance.
- Fewer opportunities for inconsistent behaviour.
- Clear separation between searching and modifying records.
- Reuse of already developed and tested functionality.

The selected supplier's database ID must be used for Amend and Delete to ensure that the correct record is targeted.

### 11. AI Assistance and Developer Decisions

#### AI assistance

ChatGPT was used to:

- Discuss the benefits of shared Jinja2 includes.
- Explain the DRY principle.
- Review supplier search interface requirements.
- Explore possible supplier-details navigation.
- Explain HTML hyperlinks and Flask URL generation.
- Compare JavaScript navigation with HTML/Jinja2 links.
- Identify ways to reuse existing CRUD functions.
- Organise the proposed implementation into manageable steps.

#### Developer-led decisions

The developer:

- Implemented shared sidebar includes across the relevant templates.
- Confirmed the supplier search was working.
- Identified the need to improve search result presentation.
- Proposed including supplier address information.
- Identified the opportunity to offer management actions from search results.
- Selected four transparent buttons beneath the supplier details.
- Questioned the need for a separate JavaScript file.
- Chose to retain the implementation within `search_supplier.html`.
- Prioritised minimal changes and reuse of existing Flask routes.

The design decisions were made through discussion, with the developer determining the preferred implementation.

### 12. Outstanding Development Tasks

The following tasks remain to be completed or verified:

- [ ] Inspect the current `search_supplier.html` template.
- [ ] Confirm relevant endpoint names in `App.py`.
- [ ] Check which address fields are returned by `searchsup.py`.
- [ ] Incorporate address details into the search interface.
- [ ] Resolve the supplier-name 404 error.
- [ ] Add the four transparent HTML/Jinja2 navigation links.
- [ ] Ensure Amend receives the selected supplier ID.
- [ ] Ensure Delete receives the selected supplier ID.
- [ ] Verify the existing deletion confirmation process.
- [ ] Test Search Again.
- [ ] Verify sidebar positioning and responsive layout.
- [ ] Retest existing search and CRUD functionality.

### 13. Development Status at End of Discussion

**Confirmed completed:**

- Shared sidebar includes added to relevant templates.
- Existing PostgreSQL supplier search working.
- Navigation design and implementation approach agreed.

**Planned but not confirmed implemented:**

- Additional address information in the search interface.
- Four transparent management links.
- Resolution of the supplier-name 404.
- Final responsive layout adjustments.

The discussions established the implementation plan but did not confirm that the new buttons or address display had been coded and tested.

### 14. Summary and Next Steps

The day's technical discussions concentrated on improving maintainability and usability while preserving existing functionality.

The key architectural decision was to use HTML, Jinja2 and existing Flask routes instead of creating additional JavaScript or duplicating supplier management code.

The next development session should begin by inspecting `search_supplier.html` and the existing routes in `App.py`.

Changes should be implemented incrementally and tested against the existing PostgreSQL supplier records.

**Priority:** Complete a reliable, maintainable supplier search and management interface.

---

**End of AI Development Log — 14 November 2026**

## AI Development Log — 16 November 2026

### Supabase PostgreSQL — amendment and verification

The developer amended supplier ID 9 through the Flask application, changing the street name from Plunch to Punch and the contact surname from Maunders to Saunders.

ChatGPT suggested independently checking the amended record in the Supabase SQL Editor using:

```sql
SELECT * FROM public.suppliers WHERE id = 9;
```

### Verification results

The development conversation records that the SQL Editor screenshot showed the following values:

| Field | Verified value |
| --- | --- |
| Supplier ID | 9 |
| Supplier name | Jill's Catering |
| Street | 677 Punch Lane |
| Contact | Jill Saunders |
| Database | Supabase PostgreSQL |

Both amendments were visible in the cloud database following the application update. This verified the application-to-cloud database update and demonstrated that the configured database credentials permitted the operation. No temporary diagnostic code was required for this test.

**Verified data flow:** Application input → Python/Flask processing → cloud PostgreSQL update → independent SQL verification.

The next steps were to retain the verification evidence and continue final application testing.

Refactor Summary: Centralising Filter and Navigation Logic for Maintainability
==============================================================================

Overview
--------

This refactor improves maintainability and readability by extracting reusable UI components, introducing centralised configuration and typed interfaces, and separating business logic from rendering. Two major areas were targeted: the **FilterSidebar** (product filters) and the **main navigation system**. The changes reduce duplication, clarify intent, and establish single sources of truth for shared behaviours and data.

1\. FilterSidebar Refactor
--------------------------

### What Changed

Previously, each filter section (**Categories**, **Year**, **Condition**) repeated near-identical JSX code: a heading followed by mapped checkbox inputs. This duplication increased the risk of inconsistencies and made accessibility updates error-prone.

To address this, a new reusable component **FilterSection** was introduced, encapsulating the repeated checkbox logic. It accepts props for title, options, selectedOptions, onToggle, and a labelSuffix for consistent accessibility labels. Each original section now renders a single component instead of inline markup.

Additionally, a **price filter** was implemented with local state (minInput, maxInput) and event handlers (applyPriceFilter, clearPriceFilter, etc.), enabling users to define a numeric range. Input handling and validation logic were localised and clearly separated from the rendering layer.

### How It Improves Maintainability

*   **Eliminates duplication:** Any future visual or accessibility update to checkbox groups requires changing only FilterSection.
    
*   **Enhances testability:** Logic for toggling filters and applying prices is now encapsulated in small, testable functions.
    
*   **Improves type safety:** Updated FilterSidebarProps with explicit types for minPrice, maxPrice, and onPriceChange.
    
*   **Easier feature extension:** Adding new filter types now takes one line of JSX using the same component pattern.
    

**Example future change:** Implementing a “Brand” filter would involve simply adding:

`<FilterSection
  title="Brand"
  options={brands}
  selectedOptions={selectedBrands}
  onToggle={onBrandToggle}
  labelSuffix="brand"
/>`

2\. Navigation System Refactor
------------------------------

### What Changed

The navigation bar previously defined slug mappings, menu structures, and hover logic inline, leading to scattered configurations and duplicated constants. The refactor introduced a **centralised configuration**:

*   **Typed interfaces:** MenuColumn, NavigationItem, and DegreeSlugMapping clearly describe the data model.
    
*   **Central constants:** DEGREE\_SLUG\_MAPPING and NAVIGATION\_ITEMS store all slugs and menu items in one location.
    
*   **Utility functions:** Extracted helpers (getDegreeSlug, getMenuItemUrl, isActivePath, getTabClassName) encapsulate recurring logic.
    
*   **Handler cleanup:** Hover and search handlers were separated from JSX, clarifying control flow.
    

### How It Improves Maintainability

*   **Single source of truth:** All navigation data now lives in one configuration object, preventing drift between duplicated definitions.
    
*   **Simplified updates:** Adding a new course group or changing a slug involves editing one constant instead of multiple files.
    
*   **Cleaner, testable logic:** Helper functions can be unit tested independently, improving reliability.
    

**Example future change:** To rename a degree slug, update:

`DEGREE_SLUG_MAPPING["Engineering"] = "new-engineering";`

3\. Overall Benefits and Reflections
------------------------------------

The refactor establishes a consistent architectural pattern: isolate repeated UI into small, typed components and move shared data or logic into single configuration points.

As subsequent work continues, developers experience clearer boundaries, faster onboarding, and fewer merge conflicts. Future A2 extensions—such as adding analytics tracking to all filters or new navigation sections—will require minimal edits and carry significantly lower risk.
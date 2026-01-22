# Entry Information Table - Sketchnote
## Template: app/views/best_guess/_entry_information_table.html.erb

---

## 📜 JAVASCRIPT SECTION (Lines 1-73)

### Citation Toggle Function
- Hides/shows citation dropdown
- Manages 6 citation types: compact_text, wikitree_inline, wikitree_ref, familytree, evidence_explained, wikipedia

### Window Load Handler
- Removes "no-javascript" elements
- Shows "javascript" elements
- Hides citation dropdown initially

### Copy Functions
- `urlCopy()` - Copies URL to clipboard
- `copy()` - Copies citation text

---

## 🎨 CSS STYLES (Lines 74-78)

- Citation container border styling
- Left-aligned table styling (th: 200px width, left-aligned)

---

## 📊 MAIN INFORMATION TABLE (Lines 79-362)

### TABLE HEADER
- Caption: "Entry Information about [Name]"

### CORE FIELDS (Always shown)
- Surname
- Given Name
- Record Type (Birth/Marriage/Death)
- Registration Date (Quarter/Year)

### LOCATION FIELDS
- District (with link & validation flags)
  - [district query] link if issues detected

### REGISTER/ENTRY NUMBER (Conditional)
- IF `register_entry_number_format`:
  - Register number
  - Entry number
- ELSE:
  - Volume (with validation)
  - Page (with navigation & validation)

### RECORD TYPE SPECIFIC FIELDS
- IF Marriage:
  - Spouse Name (with link)
  - Same page entries
- IF Birth:
  - Mother's Maiden Name
- IF Death:
  - Age at Death / Date of Birth

### METADATA FIELDS
- Transcriber(s)
- Linked records (if search & confirmed)
- Comments (if present)
- Help Text (if reference entry)
- Registered date (if search)

---

## 🧭 NAVIGATION SECTION (Lines 363-372)

IF `search_id` present:
- [◀ Previous Result] button
- [Next Result ▶] button

---

## ⚠️ QUERIES SECTION (Lines 373-408)

IF District/Volume/Page issues detected:

### District Query
- Misspelt name
- Invented name
- Bad date for district
- Name mismatch
- [back to district] link

### Volume Query
- Unexpected volume number
- [back to volume] link

### Page Query
- Unexpected page number
- Page range not checked
- [back to page] link

---

## 🔀 CONDITIONAL LOGIC FLOW

### entry_type
- "marriage" → Shows Spouse Name
- "birth" → Shows Mother's Maiden Name
- "death" → Shows Age at Death

### search
- true → Navigation links, Linked records, Registered date
- false → Different link paths

### register_entry_number_format
- true → Register/Entry number fields
- false → Volume/Page fields

### Validation Flags
- district_misspelt
- district_invented
- bad_date_for_district
- bad_volume_for_district
- bad_page_range_for_district
- page_range_not_checked

---

## 📋 REQUIRED LOCAL VARIABLES

### Required:
- `record` - Main record object
- `entry_type` - "birth", "marriage", or "death"
- `original_record` - Original record object

### Optional:
- `search` - Boolean (default: false)
- `search_id` - String (required if search: true)
- `query` - SearchQuery object
- `type` - "general" or "reference" (default: "general")

---

## 🎯 KEY FEATURES

✓ Responsive table layout
✓ Accessibility features (ARIA labels)
✓ JavaScript enhancement (progressive enhancement)
✓ Data validation indicators
✓ Navigation between records
✓ Conditional rendering based on record type
✓ Query/issue flagging system

---

## 📝 USAGE EXAMPLE

<%= render partial: 'entry_information_table', 
           locals: { 
             record: @current_record, 
             search: true, 
             entry_type: record_type.downcase, 
             query: @search_query, 
             search_id: params[:search_id], 
             original_record: @original_record, 
             type: "general" 
           } %>
*On Hold Templates are used in the Member Services Application Processing system to automatically fill the "reason" and "explain" fields in the On Hold prompt*

---

# Adding On Hold Templates
This guide will detail how to add your own templates to the MS "On Hold" page.

All templates are in the following format, each template should be on its own line:
```
Template Name;Template Reason;Template Explain
```
Note that no fields are allowed to have semicolons, they are considered special characters. All fields except the Template Name can be empty, if empty, those fields will be left alone.

For example, if you wanted to have a template for needing to verify Steam, you could do the following:
```
Steam Verification;Steam account must be verified in MAUL;In order for you to fix this you'll need to...etc
```

Extremely long lines (explains) may cause the editor to wraparound. Although this may make it a bit difficult for you (the user) to distinguish which line corresponds to which template, this is fine and will work as expected.

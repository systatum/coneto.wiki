This document defines the layering system used across components to ensure consistent stacking behavior throughout the application.

Each value represents the priority of an element when overlapping occurs. Higher values will appear above lower ones.

---

### Controls

- **Button Tip**: `9992999` → drawer  
- **Timeline**: `20` → outline when hovering  
- **Stepline**: `20` → outline when hovering  
- **Tipmenu**: `30` → searchbox  
- **Toolbar**:
  - `20` → divider  
  - `40` → focus-visible in button  

---

### Stage

- **FieldLane**: `9992999` → drawer  
- **DrawerTab**: `9991999` → wrapper  
- **PaperDialog**: `9994999` → wrapper  
- **ModalDialog**: `9991999` → wrapper  
- **OverlayBlocker**: `9991998` → wrapper  
- **Toast**: `9995999` -> container
- **NavTab**:
  - `8` → container context menu  
  - `9992999` → drawer  

---

### Content

- **Statusbar**: `9991999` → wrapper  
- **Tooltip**: `9992999` → drawer  
- **TreeList**: `9999` → show the line when given `showHierarchyLine`  

---

### Inputs

- **Capsule**: `10` → bottom line selected  
- **Datebox**: `9992999` → drawer  
- **Combobox**:
  - `9992999` → drawer  
  - `30` → searchbox  
- **Chips**: `9992999` → drawer  
- **Phonebox**: `9992999` → drawer  
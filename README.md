```mermaid
graph TD
    RA[Venous Return] --> Rv[Caval Resistance]
    Rv --> TV[Tricuspid Valve]
    TV --> Prv[RV Pressure]
    Prv --> Crv[RV Compliance]
    Prv --> PV[Pulmonary Valve]
    PV --> Rc[Characteristic Impedance]
    Rc --> L[Blood Inertance]
    L --> Node[PA Node]
    Node --> Cart[Arterial Compliance]
    Node --> Rp[Peripheral Resistance]
    Rp --> Ground
    Cart --> Ground
    Crv --> Ground
    RA --> Ground
```

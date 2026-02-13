# Right Heart-Pulmonary Artery Coupling
## Equivalent Electrical Network Diagram (4-Element Windkessel)

```mermaid
graph TD
    subgraph Right Atrium & Venous Return
        RA[Venous Return Pressure Pra] --- Rv[Caval Resistance] --> TV[Tricuspid Valve Diode]
    end

    subgraph Right Ventricle
        TV --> Prv[RV Pressure Source Prv] --- Crv[Ventricular Compliance C_rv]
    end

    subgraph Pulmonary Valve & Proximal Segment
        Prv --> PV[Pulmonary Valve Diode] --> Rc[Characteristic Impedance Rc]
    end

    subgraph Four-Element Windkessel Pulmonary Load
        Rc --> L[Blood Inertance L] --> Node1[Main Node]
        Node1 --- Cart[Arterial Compliance C]
        Node1 --> Rp[Peripheral Resistance Rp]
    end

    subgraph Venous Termination
        Rp --> RV[Right Atrial Pressure / Ground]
        Cart --- RV
        Crv --- RV
        RA --- RV
    end

    style RA fill:#f9f,stroke:#333,stroke-width:2px
    style Prv fill:#bbf,stroke:#333,stroke-width:2px
    style PV fill:#ff9,stroke:#333,stroke-width:2px
    style L fill:#e6e6fa,stroke:#333,stroke-width:2px
    style Cart fill:#9cf,stroke:#333,stroke-width:2px
```

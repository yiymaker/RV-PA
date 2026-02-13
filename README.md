```mermaid
graph LR
    subgraph 右心室
        V[+] --- Rv[Rv] --- V[-]
    end
    
    V[+] --> D[→ 肺动脉瓣 →]
    D --> Rc[■ Rc ■]
    Rc --> L[~ L ~]
    L --> Node(●)
    
    subgraph 动脉负荷
        Node --> C[|| C ||]
        Node --> Rp[■ Rp ■]
    end
    
    C --> GND[⊥]
    Rp --> GND
    Rv --> GND
```

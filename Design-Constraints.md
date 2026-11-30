# Design Constraints


## Design for Fabrication and Assembly
cloudSmoker2 is a professionally manufactured 4-layer PCB with predominantly surface mount components, fabricated and assembled through [**JLCPCB**](https://jlcpcb.com/), a low cost Chinese board manufacturer much loved by prototypers and hobbyists.   

All design / design decisions were taken with an eye towards aligning with their lower cost capabilities upfront as much as possible.   This meant, unless explicitly justified, I focused on JLCPCB's _**economic**_ options.  This cost aware design approach impacts everything from board materials, board size, solder mask colour, fabrication tolerances through to component selection. It is important to note for an assembled board, it isn't the actual component cost that drives total costs up as much as the assembly surcharges for non-standard parts.  

To minimise assembly costs, I sought to use "basic" or "preferred extended" parts which do not attract any additional assembly fees while "extended" parts cost an additional US$3 / per each group of non-basic parts.  Nevertheless, cost efficiency is only one facet of component selection, and where technically justified, I selected higher cost non-standard (extended) parts to ensure adequate performance.

### Board fabrication & assembly
JLCPCB has two cost structures for board fab:  **_economical_** and _**standard**_.

To minimize costs for a one-off hobbyist project (5 boards) using [JLCPCB](https://jlcpcb.com/) fabrication and SMD assembly, cloudSmoker2 was designed specifically for the Economic tier.


<br>

#### Lowest Cost Design Summary (4-Layer SMD)

Guidelines based on web research: 

| Design Category | Recommendation | Cost Benefit |
| :--- | :--- | :--- |
| **Dimensions** | Keep within **100mm x 100mm** | Qualifies for a significantly lower promotional price for 4-layer fabrication. |
| **SMD Parts** | Use **"Basic" parts** exclusively | **$0 loading fee**. "Extended" parts add a **$3.00 flat fee** per unique part type. |
| **Assembly Side** | Place all SMD parts on **one side** | Economic assembly only supports single-sided placement. Double-sided assembly forces you into the Standard tier with a **$50.00+ setup fee**. |
| **Solder Mask** | Choose **Green** | For 4-layer boards, the Economic assembly tier is often restricted to Green; other colors may trigger the higher-cost Standard tier. |
| **Through-Hole** | **Hand-solder yourself** | SMT assembly is automated; adding any through-hole (THT) parts adds a **$3.50 manual labor fee** plus per-joint costs. |
| **Surface Finish** | **HASL (with lead)** | Standard leaded HASL is the most budget-friendly. Lead-free HASL or ENIG (Gold) add extra costs. |
| **PCB Thickness** | Standard **1.6mm** | Standard thickness is the default; thinner or thicker boards can increase fabrication time and price. |

#### Key Cost-Saving Strategies

*   **The "17-Part" Rule**: If your design requires more than **17 unique Extended parts**, the [Standard service](https://jlcpcb.com/help/article/pcb-assembly-price) can actually be cheaper. This is because the Standard tier charges a lower per-part loading fee (~$1.50) compared to the Economic tier's $3.00 fee.
*   **Search for "Basic" Alternatives**: Before finalizing your layout, filter the [JLCPCB Parts Library](https://jlcpcb.com) for "Basic" components. Using two "Basic" resistors to achieve a specific value is often cheaper than using one "Extended" resistor.
*   **Avoid "Standard Only" Parts**: Some advanced components (like certain BGA or very fine-pitch chips) are ineligible for Economic assembly. Including one of these will automatically move your entire order to the **Standard PCBA** tier.

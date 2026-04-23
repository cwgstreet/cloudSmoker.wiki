# Design Constraints


## Design for Fabrication and Assembly
Ver2 will be based on professionally manufactured 4-layer PCB with predominantly surface mount components.  At this early stage, it is likely this will be done through [**JLCPCB**](https://jlcpcb.com/) - a low cost Chinese board manufacturer much loved by prototypers and hobbyists.   

Consequently, it is helpful to design  to their capabilities upfront and to optimise design decisions, unless explicitly justified, on lowest cost / standard options.  This impacts everything from board materials, board size, (fabrication) tolerances to component selection.

Board fabrication & assembly
JLCPCB has two cost structures for board fab:  economical and standardise

To minimize costs for a one-off hobbyist project (5 boards) using [JLCPCB](https://jlcpcb.com/) fabrication and SMD assembly, design specifically for the Economic tier.

To minimize costs for a one-off hobbyist 4-layer project (5 boards) using [JLCPCB](https://jlcpcb.com/) fabrication and SMD assembly, design specifically for the **Economic** tier.

<br>
<br>

#### Lowest Cost Design Summary (4-Layer SMD)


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
*   **Keep JLC Order Number**: Allow [JLCPCB](https://jlcpcb.com/) to print their internal order number on the board. Selecting "Specify Location" or "Remove Order Number" typically adds a small service charge.

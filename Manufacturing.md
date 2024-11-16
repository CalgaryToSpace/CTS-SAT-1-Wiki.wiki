# Manufacturing

This page is primarily for Structural's usage. It's to help new members know what training they need to do to be able to manufacture, along with a list of purposefully-manufactured (not member-training pieces to prove their readiness) parts.

## What Newbies Need To Train 
This is a list of the parts new structural members need to prove they can make before being freely allowed to manufacture things for the subteam.
  - Part number 1
  - Part number 2
  - Part number 3

## How to start manufacturing your part 
  - Choose the thickness material.
First things, please note choosing the right thickness material will save time and cost in manufacturing. Even if you are a student and have free access to machine shop/material, your time is also considered as money.

Based on the design of your satellite, go to the McMaster website to determine the size/thickness of materials commonly used in the industry. For example, if the designed part has a thickness of **15mm**, you can choose 5/8” (15.88mm) or 3/4” (19.05mm) material. Unfortunately, a lot of satellite organizations use metric dimensions while many materials in Canada use imperial units. Please use table ## as a reference when you check the material thickness in McMaster.  It shows in both inch and mm units. 

It depends on your design to choose between 5/8” (15.88mm) or 3/4” (19.05mm) material.  Let's say your stock is already in the exact size of your designed part and you do not care about the surface finish of the part, you might want to select 5/8” material. However, if your stock is oversized and the surface finish needs to be flush since it mates with other parts, you might want to choose 3/4" material. The reason is you need some extra material thickness to clump material on a machine device. 

Exact Size Stock (5/8" material):
  * Use this if the stock dimensions already match your design requirements.
  * It minimizes waste and reduces machining time and costs.
  * Best for situations where the surface finish and precision are not critical factors.
Oversized Stock or Critical Surface Finish (3/4" material):
  * Allows for extra material to securely clamp onto machining fixtures without compromising the final part dimensions.
  * Ensures a smooth, flush surface finish when the part must mate precisely with other components.
  * Offers room for fine-tuning and error correction during machining.

In short, when surface finish and precision are essential, it's worth the extra material and machining effort to start with 3/4". Conversely, for simplicity and cost-efficiency, 5/8" is ideal when precision clamping and finish aren't priorities.

You might be also wondering why we do not choose 11/16” thickness material. If you go to the McMaster website and search for 11/16” thickness material, McMaster-Carr offers very few options for 11/16" material. This makes it challenging to find a specific material type, size, or finish for your needs. Custom or less common thicknesses like 11/16" often require special orders, which can increase cost and lead time. Sticking with standard sizes helps avoid these delays and reduces expenses. Materials in 5/8" and 3/4" thicknesses are far more common and widely available. This means you have a greater variety of materials (e.g., aluminum alloys, steels, plastics) and dimensions to choose from. Student shops and general-purpose machine shops are more likely to stock standard thicknesses like 5/8" and 3/4" due to their widespread use and accessibility. By keeping material availability in mind, especially for student or budget-constrained projects, you streamline the process and ensure compatibility with standard shop resources. It’s always a good idea to design around what’s easily attainable unless there's a compelling reason to deviate.

Please note that the width and height of the material are other important factors. However, those are much easier to control even if you have oversized stock. If the stock's width and height are oversized, they can be easily trimmed down using tools like a bandsaw or waterjet cutter, which are standard equipment in most student shops. Waterjets, for example, can cut through a variety of materials and thicknesses with high precision, making them ideal for initial stock preparation. However, waterjet can only control the height and width of the material and cannot control the material thickness. Reducing width and height with these methods is typically faster and less expensive than working with a non-standard thickness, which might require extensive machining or special ordering.


## Parts Table

| McMaster Link | Thickness (Inch) | Thickness (mm) |
| --- | --- | --- |
| [0.016"](https://www.mcmaster.com/products/metals/aluminum~/multipurpose-6061-aluminum-sheets-and-bars-7/shape~sheet-and-bar/thickness~3-16/thickness~0-1875/thickness~1-16/thickness~0-0625/thickness~16-mil/thickness~0-016/) | 0.016 | 0.4064 |
| [0.025"](https://www.mcmaster.com/products/metals/aluminum~/multipurpose-6061-aluminum-sheets-and-bars-7/shape~sheet-and-bar/thickness~3-16/thickness~0-1875/thickness~1-16/thickness~0-0625/thickness~0-0250/thickness~0-025/) | 0.025 | 0.635|

## What's Been Manufactured 
This is a list of things that have been manufactured. It is arranged by chronological completion date, with incomplete components being given a status. It also shows who manufactured the component.
  - This is the first completed part. It was completed on MM/DD/YYYY. It was made by XYZ.
  - This is the second completed part. It was completed on MM/DD/YYYY. It was made by ABC.
  - This is the third part. It is incomplete, & is currently (some status, TBD by Software?). It is being worked on by DEF. It affects the <following subsystem/following subteam>
### CTS-SAT-1 Fastener Selection Process 

The CTS-SAT-1 frame primarily uses 316 Stainless Steel Socket Head Fasteners (M2.5 x 0.45) 6 - 12mm in length.\\ 
M2 316 Stainless Steel Countersunk Philips fasteners are used for mounting the deployment switches.\\
M3 316 Stainless Steel threaded Rod is used for securing the PC104 Main Stack as 3.2mm is the default PCB hole size.\\ Aluminum spacers go in between the PCBs.\\ 
Aluminum Standoffs are used to secure the PiCam.

Selection considerations:
In our research of the fasteners other cubesats have used 18-8(AKA 304) Stainless Steel Socket Head or Flat Head (Countersunk) are the most common. M2.5 seems to be the most standard size. Torx or Hex drivers. Torx is preferred as it strips less easily but there are less sizes/types of fasteners available that use Torx.

Coated Fasteners such as galvanized steel are not generally allowed in the design specs.  

We choose to use 316 instead of 18-8 because it is less magnetic than 18-8 with similar/better mechanical properties and minimal cost difference.

We used hex head drives as Torx was not available in 316 for the sizes we needed.

We went with socket heads primarily to simplify manufacturing by avoiding countersinking which also wasn't possible in some locations due to the thickness of the sheet metal we were using. Button head fasteners would also be acceptable but they are harder to handle during assembly.

Stainless Steel Helicoil inserts may be be used to increase thread strength and reduce the chances of aluminum threads becoming deformed from repeated use.


# Project Overview: Our World In Data 🌍 

## 1. Project Goal
The purpose of this project is to explore intuitive and visually engaging ways to present real‑world data.  
For this initial release, the following global demographic datasets are included:

- **Population by nation**
- **Median age by nation**
- **Life expectancy by nation**
- **Population growth rate by nation**

The webpage is designed with extensibility in mind—new datasets can be added with minimal effort.

These particular metrics were chosen out of a curiosity about how global population patterns have shifted over time, especially in a world where concerns about overpopulation and resource demand are increasingly relevant. Together, these datasets offer a compelling look at demographic trends and how they interact.

---

## 2. Documentation

The project began with a simple question: **how have global populations changed over time, and what patterns emerge when visualizing those changes?** From this starting point, the design expanded into a broader exploration of demographic trends using multiple datasets that felt both relevant and visually interesting. The goal was not only to create clear charts, but also to experiment with creative and interactive ways of presenting the data.

### Early Concept

The very first prototype consisted of a basic **scatterplot** placed next to a **bar chart**. While functional, this layout was limited and visually unengaging. It served mainly as a proof of concept for loading and rendering the data.

<img width="595" height="306" alt="image" src="https://github.com/user-attachments/assets/4b439df5-5aed-4f22-bceb-e438c786484f" />

### Adding Country Selection

The next major improvement was the addition of a **country search panel** beside the scatterplot. With such a large dataset and a flexible exploration approach, it became clear that users needed a way to filter and focus on specific countries of interest. This change significantly improved usability.

Because of this new layout, the bar chart was moved **below** the scatterplot. A **timeline with a play button** was planned beneath the bar chart, allowing users to step through the years instead of viewing all years simultaneously.

<img width="570" height="505" alt="image" src="https://github.com/user-attachments/assets/d1ca0f13-6b11-490a-8a11-1f7d5827bbb6" />

### Consolidating Datasets and Expanding Visuals

After experimenting with multiple pages, the design shifted toward a more streamlined structure:

- One page dedicated to **single‑dataset exploration**
- Another page focused on **comparing datasets**

This led to the introduction of a **dataset dropdown**, allowing users to switch between datasets without leaving the page. A **world map visualization** was also added, complete with its own timeline and play button to mirror the bar chart’s interactivity.

<img width="491" height="768" alt="image" src="https://github.com/user-attachments/assets/fbc34f92-6b1e-42f9-ab07-eeeb5f9c3c9f" />

### Multi‑Graph Interaction Set

At this stage, another set of three coordinated visualizations was introduced: a **bar chart**, a **scatterplot**, and a **world map** that all updated together. Users could interact with any one of the three, and the system would automatically update the others to reflect:

- **Which bins countries fell into** (bar chart)  
- **How countries ranked relative to one another** (scatterplot)  
- **Where those countries were located geographically** (world map)

This tri‑linked approach created a more immersive and intuitive exploration experience, letting users understand the same data from multiple perspectives at once.

<img width="1347" height="611" alt="image" src="https://github.com/user-attachments/assets/d0273e54-9cdf-4675-902f-2bf8dc7e0dd3" />

### Comparative Analysis Charts

The final major addition was the **Comparative Analysis Charts** page. This view reused many of the existing visual components but added deeper customization:

- Users can set the **X‑axis**, **Y‑axis**, and **circle size (R)**  
- Users can filter countries just as in the single‑dataset view  
- The layout supports exploring relationships between variables rather than viewing them in isolation  

This design was heavily inspired by **Gapminder**, whose interactive charts offer a high degree of exploratory freedom. The goal was to create a simplified but flexible version of that experience—something intuitive, interactive, and fun to explore.

<img width="503" height="525" alt="image" src="https://github.com/user-attachments/assets/dc16ee25-a120-4016-91af-f1c9d0125acd" />

---

## 3. Walkthrough

A full, detailed walkthrough—covering all features, attributes, and design decisions—will be available here:  
**([Project 1: Walkthrough](https://github.com/DylanBvPro/Visual-Interfaces-Projects/wiki/Project-1:-Walkthrough))**


### Quick Start

1. Launch the project locally, or connect to the hosted version.  
2. Navigate to **Project 1** using the top banner or the Projects section.  
3. You will arrive at the **Single Statistic Charts** page.

<img width="1881" height="910" alt="image" src="https://github.com/user-attachments/assets/dd49297f-1412-40ec-83d2-1ef03a267fa4" />

On the right side of the page, you’ll find a dropdown menu that allows you to select which dataset you want to view. When you choose a dataset, all charts on the page will automatically update to reflect your selection.

You can also **click and drag** across the scatterplot to highlight specific data points. Any point partially within the drag area will be isolated, and the comparative analysis charts will update to show only the selected countries.

To add or remove countries manually, use the **checkbox list** in the search bar on the right side of the scatterplot.

Hovering over any data point will display additional details about that specific value.

For dense datasets, you can use the **up and down arrow keys** to move between nearby points, making it easier to explore crowded regions of the chart.

![Recording 2026-02-23 032635](https://github.com/user-attachments/assets/209377e6-4150-4856-9275-03c21628e19b)

Scrolling down, you’ll find the **bar chart**, which is linked to the selected dataset and includes a **play bar** that animates the data across all available years.

![Recording 2026-02-23 033054](https://github.com/user-attachments/assets/0a693a8e-fd9e-4f65-8dac-c9b853e1dce1)

Below the bar chart, there is a set of interactive maps that let you explore the selected data in multiple ways. The first map places each country within a scatterplot-style ranking, alongside a bar chart divided into eight categories. A blue bar highlights the specific “bin” your selected countries fall into, while a grey outline shows the overall data distribution.

Further down, an additional interactive map allows you to directly manage your dataset: click a country to add it, or click a highlighted country to remove it from your selection.

![Recording 2026-02-26 170129](https://github.com/user-attachments/assets/f07a255d-cfd2-4546-9b99-bcb2df544b56)

Below the chart cluster is the **interactive world map**, which can be hovered over for additional details and also includes a play bar to animate the dataset across relevant years.

![Recording 2026-02-23 033753](https://github.com/user-attachments/assets/193c9c9b-3a1c-4192-aa00-e44dba9c08fe)

Next, navigate to the top banner and click on **Comparative Analysis Charts**.

This page will look similar to the **Single Statistic Charts** page, but here you can interact with multiple variables at once. The following controls are available:

- **R** — controls the size of each circle (radius) 
- **X** — sets the variable for the horizontal axis  
- **Y** — sets the variable for the vertical axis   
- **Data Visualization Type** — defaults to *Scatterplot*; all other options are experimental and may behave unpredictably
- **Year** — available only when neither X nor Y is set to *Year*  

This page allows you to explore relationships between variables and visualize how different metrics interact across countries and years.

![Recording 2026-02-23 035511](https://github.com/user-attachments/assets/100d0777-aa2a-46c7-acbb-2d06fa827364)

Outside of the scatterplot, the other visualization options are more experimental. They function correctly, but they can be difficult to interpret if you’re not already familiar with how those visualization types work.

![Recording 2026-02-26 151257](https://github.com/user-attachments/assets/a03d19ca-df0c-4fec-b96b-3f91e92b1ae9)

The chart can become confusing for a user when Select All is enabled while Year is still assigned to either the X or Y axis. In that situation, every country is plotted for every available year, creating dense overlap and making the visualization difficult to read. Select All works best when neither axis uses Year, since each country then appears only once and the chart remains clear.

![Recording 2026-02-26 151833](https://github.com/user-attachments/assets/4edb2981-abc6-49a4-8432-a93754d91846)

Below the graph, you’ll find a bar chart. This chart provides another point of comparison against the more advanced visualization above. Functionally, it behaves the same as the single‑statistic bar chart, offering a simpler way to compare values across countries.

For a more extensive demo with additional details and images, please refer to the **[Project 1: Walkthrough](https://github.com/DylanBvPro/Visual-Interfaces-Projects/wiki/Project-1:-Walkthrough)** page.

---

## 4. Findings

Across the current datasets—**life expectancy**, **population growth rate**, and **median age**—a clear demographic pattern emerges: people are living longer, populations are aging, and growth rates are slowing. While the specifics vary by region, the overall global direction remains consistent.

### Key Observations

- **Life expectancy continues to rise.**  
  Most countries show long-term improvements driven by advances in medicine, sanitation, nutrition, and general healthcare access.

- **Population growth rates are declining or stabilizing.**  
  Nations that once experienced rapid growth are now seeing slower increases, and some are approaching zero or negative growth.

- **Median age is increasing worldwide.**  
  As life expectancy rises and birth rates fall, the average age of populations shifts upward, which aligns with the other observed trends.

### Interpretation of These Trends

Taken together, these indicators suggest a world where **people are living longer but having fewer children**, resulting in an increasingly older global population. Several factors may contribute to this:

- **Improved healthcare and medical access**, allowing individuals to live longer, healthier lives.  
- **Rising economic pressures**, including the cost of raising children, housing, and education.  
- **Higher resource demands and urbanization**, which often correlate with smaller family sizes.  
- **Shifting social norms**, such as delayed marriage and parenthood.

From these patterns, one reasonable interpretation is that **longer lifespans combined with lower birth rates are producing a more aged population overall**. However, this topic is complex, and multiple interpretations are possible depending on the region and the specific variables considered.

### Limitations and Need for Additional Data

The current datasets provide a strong foundation, but they represent only part of the demographic picture. A more complete analysis would benefit from additional variables such as:

- Fertility rates  
- Migration patterns  
- Economic indicators  
- Healthcare access metrics  
- Education levels  
- Urban vs. rural population distributions  

More data and broader datasets would help refine these interpretations and allow for stronger verification of the trends observed so far.

---

## 5. Acknowledgements

**Data Sources**  
- Global demographic data provided by **Our World in Data**  
  [https://ourworldindata.org/](https://ourworldindata.org/)

**UI Boilerplate**  
- Initial multi‑page HTML structure adapted from this CodeSandbox template, then modified with the assistance of A.I.  
  [CodeSandbox Template](https://codesandbox.io/p/sandbox/multi-page-html-0ejcp?file=%2Fpages%2Fabout.html%3A14%2C3-15%2C1)

**Country ISO Code Mapping**  
- Base ISO2 conversion logic derived in part from this implementation:  
  [vtex/country-iso-3-to-2](https://github.com/vtex/country-iso-3-to-2/blob/master/index.js)

**CSS & UI Enhancements**  
- Popup and interface element techniques referenced from GeeksforGeeks tutorials  
  [How to Create a Popup Box](https://www.geeksforgeeks.org/html/how-to-create-popup-box-using-html-and-css/)

**Data Visualization Inspiration**  
- Statistical distribution references and visualization ideas from DataScienceDojo  
  [Types of Statistical Distributions in ML](https://datasciencedojo.com/blog/types-of-statistical-distributions-in-ml/)

**Design Inspiration**
- Gapminder heavily influenced the early design direction and goals of this project, especially its interactive and comparative visual style.  
  [Explore their platform](https://www.gapminder.org/tools)

**Development Assistance**  
- GitHub Copilot provided support during development and debugging.

**Writing & Editing Support**  
- Copilot assisted with spelling, punctuation, and clarity improvements throughout this wiki page.

---

## 6. Final Thoughts / Conclusion

### A. Reflections  
This project became a genuinely engaging exploration of D3, data distribution, and data manipulation. Working through the challenges pushed me to better understand how visual encodings, interactivity, and dataset structure all influence the final result.  

I’ll be honest: without the ability to use AI tools, I would have had to significantly scale back the scope. AI accelerated the tedious parts—debugging, spacing adjustments, date calculations, and general troubleshooting—allowing me to focus more on design decisions and experimentation. It feels only right to acknowledge GitHub Copilot and other AI assistants for the support they provided throughout development.

### B. Looking Ahead  
If I had more time (and fewer competing priorities), my next step would be a full cleanup pass on the codebase. Right now, I estimate there’s roughly **10–15% redundant code** and **5–10% dead or legacy code** lingering from earlier iterations. With additional time, I would consolidate repeated logic, remove bloat, and bring everything in line with cleaner development practices.  

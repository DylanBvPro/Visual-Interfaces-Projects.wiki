# Project 1: Walkthrough

This walkthrough provides a complete tour of **Project 1: Our World in Data Visualization**, covering every major feature, interaction pattern, and design choice. It is intended as a comprehensive guide for new users and a reference for anyone exploring the project’s interactive charts and comparative tools.

---

## 1. Getting Started

### Accessing the Project
1. Launch the project locally **or** open the hosted version at [Project Portfolio](https://dylanbvpro.github.io/Visual-Interfaces-Projects/) _(Note: A current issue requires navigating through a second page; this will be fixed in a future update)_.  
2. Navigate to **Project 1** using the top navigation bar or the Projects section.  
3. You will arrive at the **Single Statistic Charts** page, the primary hub for exploring individual datasets.

<img width="1830" height="941" alt="image" src="https://github.com/user-attachments/assets/8182ae61-42c5-4cc2-9823-4e6183659d25" />

![Recording 2026-02-26 1624001](https://github.com/user-attachments/assets/46aa92f3-ecd1-4806-9ca3-8d79cd9305d7)

---

## 2. Single Statistic Charts

This page focuses on exploring **one dataset at a time** using a coordinated set of interactive visualizations.

![Recording 2026-02-26 164916](https://github.com/user-attachments/assets/bafc14c3-5c1a-4706-9584-dbc7a8df5b24)

### Dataset Selection
A dropdown menu on the right side of the page allows you to choose which dataset to view. Selecting a dataset automatically updates:

- The scatterplot  
- The bar chart  
- The interactive maps  
- The timeline animations  

All visualizations remain synchronized.

![Recording 2026-02-26 165226](https://github.com/user-attachments/assets/b2a7727d-8d27-4c68-948c-ded3eaffebf2)

---

## 3. Scatterplot Interaction

The scatterplot is the primary tool for exploring country‑level data.

### Key Interactions
- **Click and drag selection**  
  Drag across the scatterplot to highlight specific data points. Any point partially inside the selection box becomes active. All linked charts update to show only the selected countries.

- **Country search and filtering**  
  A searchable checkbox list allows you to add or remove countries manually. This is especially useful for large datasets.

- **Hover tooltips**  
  Hovering over a point reveals detailed information about that country’s value for the selected dataset.

- **Keyboard navigation**  
  Use the **up** and **down arrow keys** to move between nearby points—helpful when the chart becomes visually dense.

![Recording 2026-02-23 032635](https://github.com/user-attachments/assets/a6f71d77-f04c-4bf8-9943-1777314041d0)

---

## 4. Bar Chart and Timeline

Scrolling down reveals a linked **bar chart** that displays the same dataset in ranked order.

### Features
- **Timeline / Play Bar**  
  A play button animates the data across all available years, showing how rankings shift over time.

- **Linked Selection**  
  Any country selected in the scatterplot is highlighted in the bar chart.

![Recording 2026-02-26 165916](https://github.com/user-attachments/assets/cb3625b2-d5cf-40cf-a73a-82d488f7734d)

---

## 5. Multi‑Graph Interaction Set

Below the bar chart is a coordinated set of three visualizations:

1. **A bar chart divided into eight bins**  
2. **A scatterplot‑style ranking map**  
3. **A geographic world map**

These three charts update together and provide different perspectives on the same data.

### What Each Chart Shows
- **Bins (Bar Chart)**  
  Countries are grouped into eight value ranges. A blue bar highlights the bin your selected countries fall into, while a grey outline shows the global distribution.

- **Rankings (Scatterplot Map)**  
  Countries are positioned based on their ranking within the dataset.

- **Geography (World Map)**  
  Countries are shaded based on their value, allowing spatial patterns to emerge.

### Interactions
- **Click a country to add it to your selection**  
- **Click a highlighted country to remove it**  
- **Hover for details**  

![Recording 2026-02-26 170129](https://github.com/user-attachments/assets/f07a255d-cfd2-4546-9b99-bcb2df544b56)

---

## 6. Yearly World Map

Further down the page is a second world map designed for **yearly dataset viewer**.

### Interactions
- **Hover for details**  
- **Use the play bar** to animate the map across years

This map is ideal for exploring regional patterns and selecting countries visually.

![Recording 2026-02-23 033753](https://github.com/user-attachments/assets/193c9c9b-3a1c-4192-aa00-e44dba9c08fe)

---

## 7. Comparative Analysis Charts

Navigate to **Comparative Analysis Charts** using the top banner.  
This page expands the project’s capabilities by allowing users to compare **multiple variables at once**.

### Customizable Controls
- **X** — sets the horizontal axis  
- **Y** — sets the vertical axis  
- **R** — controls circle size (radius)  
- **Year** — available only when neither axis uses *Year*  
- **Visualization Type** — defaults to *Scatterplot*; other types are experimental  

### Interactions
- **Hover for details**
- **Buttons**  
  * **Select All** selects every country except the *World* aggregate category.  
  * **Clear All** removes all currently selected countries. 
- **Click and drag selection**  
  Drag across the scatterplot to highlight specific data points. Any point partially inside the selection box becomes active. All linked charts update to show only the selected countries.
- **Keyboard navigation**  
  Use the **up** and **down arrow keys** to move between nearby points—helpful when the chart becomes visually dense.

This page is designed for exploring relationships between datasets, such as how life expectancy correlates with population growth or median age.

![Recording 2026-02-23 035511](https://github.com/user-attachments/assets/100d0777-aa2a-46c7-acbb-2d06fa827364)

### Notes on Visualization Types
Outside of the scatterplot, the alternative visualization modes are functional but experimental. They may be harder to interpret without prior familiarity.

![Recording 2026-02-26 151257](https://github.com/user-attachments/assets/a03d19ca-df0c-4fec-b96b-3f91e92b1ae9)

### Important Behavior: Select All + Year Axis
If **Select All** is enabled while **Year** is assigned to X or Y:

- Every country is plotted for every year  
- The chart becomes extremely dense  
- Overlapping points make interpretation difficult  

For best clarity, avoid using Year on either axis when Select All is active.

![Recording 2026-02-26 151833](https://github.com/user-attachments/assets/4edb2981-abc6-49a4-8432-a93754d91846)

---

## 8. Comparative Bar Chart

Below the comparative scatterplot is a bar chart that mirrors the functionality of the single‑statistic bar chart. It provides a simpler, more traditional comparison of the selected variables across countries.

### Interactions
- **Hover for details**  
- **Use the play bar** to animate the bar chart across years
# Meal Delivery Tableau Project

A Tableau analytical project that evaluates meal-delivery operations, customer demand, promotions, cuisine performance, regional center performance, and future order revenue.

## Project Contents

- `Meal_Delivery_Project.twbx` - Tableau packaged workbook containing the dashboards, worksheets, and extracted data.
- `image (1) (1).png` - Operations area and promotion influence dashboard preview.
- `image (2) (1).png` - Cuisine-category dashboard preview.
- `image (3) (1).png` - Region and center-type dashboard preview.

## Dashboard Overview

### Meal Story
Provides an overall narrative view of meal, cuisine, category, region, and center performance.

### Cuisine-Category Dashboard
Explores meal revenue across cuisines and categories.

Key views include:
- Total revenue share by meal category
- Total revenue by cuisine
- Revenue by cuisine and category

### Region-Center Type Dashboard
Analyzes revenue and order performance across regions and center types.

Key views include:
- Revenue share by region
- Revenue by region and center type
- Revenue by center type
- A 10-week total-revenue forecast

### Op Area & Promo Influence-Dashboard
Examines how operational area and promotions influence revenue and order activity.

Key views include:
- Influence of operation area on total revenue
- Influence of email and homepage promotions on cuisine category
- Promotion influence by center type
- Promotion and cuisine-area comparisons

### Forecast Dashboard
Uses Tableau forecasting to estimate future demand and revenue trends.

## Available Filters

The packaged workbook includes interactive filters for:

- Week
- Region code
- City code
- Center type
- Center ID
- Category
- Cuisine
- Revenue, orders, or discount measure

## Measures and Dimensions

Main measures include:

- Total revenue
- Total base revenue
- Total orders
- Total discount
- Total discount percentage
- Promotional orders
- Promotional order percentage

Main dimensions include:

- Week
- Region code
- City code
- Center ID
- Center type
- Category
- Cuisine
- Operation area
- Meal ID
- Promotion indicators

## How to Use

1. Install [Tableau Desktop](https://www.tableau.com/products/desktop) or open the workbook in a compatible Tableau environment.
2. Open `Meal_Delivery_Project.twbx`.
3. Use the tabs along the bottom to navigate between stories, dashboards, and worksheets.
4. Adjust the filters in the right-side filter pane and select dashboard marks to explore the data.
5. Switch the `Revenue|Orders|Disc.` parameter to analyze revenue, orders, or discounts.

## Example Dashboard Previews

### Cuisine and Category

![Cuisine-Category Dashboard](image%20%282%29%20%281%29.png)

### Region and Center Type

![Region-Center Type Dashboard](image%20%283%29%20%281%29.png)

### Operations Area and Promotion Influence

![Operations Area and Promotion Influence Dashboard](image%20%281%29%20%281%29.png)

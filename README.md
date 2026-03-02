Zion Black – Grazioso Salvare Rescue Dashboard
Project Overview

This project is a dashboard for Grazioso Salvare, a rescue organization that tracks animals for water, mountain/wilderness, and disaster rescue operations. The dashboard connects to a MongoDB database using a CRUD Python module, displays animal records in a table, and includes interactive visualizations like geolocation maps and breed distribution charts.

The dashboard is implemented using JupyterDash, Dash, Plotly, and Dash Leaflet, providing an interactive interface to explore and filter animal data.

Features

Interactive Data Table: Displays all animal records with sorting, filtering, and row selection.

Filtering: Radio buttons allow filtering by rescue type: water, mountain/wilderness, or disaster.

Geolocation Map: Shows animal locations using latitude and longitude on an interactive map.

Breed Distribution Pie Chart: Visualizes the number of animals per breed.

CRUD Integration: Database operations (create, read, update, delete) are handled through a reusable Python module, keeping the dashboard code clean and modular.

Responsive Design: Components update dynamically based on user interaction.

Installation

Clone this repository:

git clone [https://github.com/zionblack2025/CS-330--8-2-Journal-Portfolio-Item.git]
(https://github.com/zionblack2025/Client-Serve-8-2-Journal-Portfolio-Item.git)

Install required Python packages:

pip install jupyter_dash dash dash_leaflet pandas numpy matplotlib plotly

Ensure MongoDB is running and the CRUD Python module is correctly configured with your database credentials.

Add the logo image (Grazioso Salvare Logo.png) in the same folder as your dashboard script.

Run the dashboard in JupyterLab or Jupyter Notebook:

app.run_server(mode='jupyterlab')

How the Dashboard Works

Data Retrieval: The AnimalShelterCRUD module connects to the database and fetches records.

Data Processing: _id fields from MongoDB are removed to prevent errors in the Dash table.

Dashboard Layout:

Header and logo display

Filter radio buttons

Interactive table

Maps and pie charts for visual analysis

Callbacks:

Update table data based on filter selection.

Update geolocation map and breed chart dynamically.

Highlight selected table cells.

Reflection
Writing Maintainable, Readable, and Adaptable Code

Creating a separate CRUD Python module allowed me to keep database logic separate from the dashboard layout and visualization logic. This modular design makes the code easier to read, debug, and update. It also allows reusing the CRUD module in future projects, like other dashboards or reporting tools, without rewriting database queries.

Problem-Solving Approach as a Computer Scientist

I approached this project by analyzing the client’s requirements, planning the database schema, and designing modular functions for the dashboard. This differs from smaller assignments in previous courses because it required integrating multiple components (database, table, filters, maps, charts) to meet client needs. In future projects, I will continue using modular design, pseudocode, and step-by-step testing to ensure robust database solutions.

Importance of Computer Science in Real-World Applications

Computer scientists develop software solutions that help organizations work efficiently. By building this dashboard, Grazioso Salvare can manage and visualize animal rescue data effectively, reducing manual work and enabling informed decision-making. Projects like this demonstrate how computer science enhances operational efficiency and supports business goals.

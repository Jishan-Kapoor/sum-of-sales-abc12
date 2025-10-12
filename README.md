# Sales Summary seed123

## Summary

The "Sales Summary seed123" is a static web application that calculates the total sales from a CSV file named `data.csv`. The application sets the page title, displays the total sales in a designated HTML element, presents a Bootstrap table listing each product with its total sales, and harnesses Bootstrap 5 for styling.

## Setup

Follow these steps to deploy the application on GitHub Pages:

1. **Fork the Repository**: Start by forking the repository to your GitHub account.
2. **Clone the Repository**: Clone the forked repository to your local machine using the command:
   ```shell
   git clone https://github.com/your-username/repository-name.git
   ```
3. **Upload `data.csv`**: Ensure the `data.csv` file is added to the project directory. This file should include columns for products and sales data.
4. **Commit Changes**: Add, commit, and push the `data.csv` file to the GitHub repository:
   ```shell
   git add data.csv
   git commit -m "Add data.csv with sales data"
   git push origin main
   ```
5. **Enable GitHub Pages**: Navigate to the repository settings on GitHub, scroll to the "Pages" section, choose the main branch as the source, and save.
6. **Access the Application**: Your static web app will be published at `https://your-username.github.io/repository-name`.

## Usage

- **Accessing the Page**: Visit the URL `https://your-username.github.io/repository-name` to use the application.
- **Query Parameters/Configurations**: No query parameters or additional configuration options are required.
- **Key Features**:
  - **Auto-loading Sales Data**: Upon accessing, the app retrieves and calculates the total sales from `data.csv`.
  - **Dynamic Title Update**: The application sets the page title to "Sales Summary seed123".
  - **Styled with Bootstrap**: The page loads Bootstrap 5 via jsdelivr for a professional design.
  - **Sales Display**: The total sales are displayed inside the HTML element with the ID `#total-sales`.
  - **Product Sales Table**: Displays a Bootstrap table with the ID `#product-sales` listing each product and its total sales, ensuring `#total-sales` remains accurate.

## Code Explanation

- **Technical Overview**: The application consists of an HTML file linking to a JavaScript script that reads and processes `data.csv`. The JavaScript calculates the sum of the sales column and updates the DOM elements accordingly, including rendering the product sales in a Bootstrap table.
- **Key Libraries**: The web app uses Bootstrap 5 for styling, loaded from `https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css`.
- **Important Logic**:
  - The script fetches `data.csv` using the Fetch API.
  - A CSV parsing function reads and computes the total of the sales column.
  - The script dynamically updates the entire sales and populates the `#product-sales` table with detailed product sales data.
  - The sum is then displayed dynamically in the HTML element with the ID `#total-sales`.

## License

This project is licensed under the MIT License.
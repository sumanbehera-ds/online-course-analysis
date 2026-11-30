# Refresh the report from your CSV

The `.pbix` stores the path of the CSV it was built from, usually an absolute path on the author's computer. To use the report with your own copy of the data:

1. Download `Online_Course_Analysis.pbix` and your CSV from this repository's `data/` folder.
2. Open the `.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
3. Go to **Home > Transform data > Data source settings**.
4. Select the CSV source, click **Change Source...**, browse to your file and click **OK**.
5. Click **Close & Apply**, then **Refresh**.

## If a visual breaks after refresh

- - Check that the column names in the CSV are unchanged (Category, Sub-Category, Course Type, Language, Number of viewers, Duration, Rating, Skills, Instructors, Subtitle Languages). A renamed column breaks the visuals that use it.
- In **Transform data**, open each query and look for a step with an error icon, usually a changed-type or removed-column step.
- In the **Model** view, confirm the relationship between `Online_Courses` and `Teachers` still exists.

## Publishing changes

To update the live dashboard after a refresh, use **Home > Publish** in Power BI Desktop and replace the existing report in the same workspace. Republishing over the existing report normally keeps the public link, but open the README link afterwards to confirm it still works.

## Procedure for making an update
* Gather all request to be included under the update milestone
* Move through the requests via the milestone page

## Procedure for releasing an update
1. Check the milestone page for requests
2. Save the `.ai` file.
3. Export the `current.svg` file with the Ocean, Geography, Country, and Lake layers.
4. [Optimize](https://jakearchibald.github.io/svgomg/) the SVG.
5. Fix the `viewbox` attribute capitalization.
6. Include the SVG in `index.html`. Remove the styling in `<defs>`.
7. Export `political.png` with the Ocean, Geography, Country, and Lake layers.
8. Export `politicalnames.png` with the Ocean, Geography, Country, Lake, and Country Name layers.
9. Include duplicates of `political.png` and `politicalnames.png` suffixed with the update version in the archives.
10. Add any new countries to the `countryInfo` object in `svg.js`.
11. Test the update locally.
12. Commit and push the changes.
13. Pull the changes on the server.
14. Publicize.
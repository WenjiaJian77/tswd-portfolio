| [home page](https://wenjiajian77.github.io/tswd-portfolio/)  | [data viz examples](dataviz-examples) | [critique by design](critique-by-design) | [final project I](final-project-part-one) | [final project II](final-project-part-two) | [final project III](final-project-part-three) |

# The final data story

## Find Your White Christmas

**[→ Read the final story on Shorthand](https://carnegiemellon.shorthandstories.com/find-your-white-christmas/index.html)**

*Start in Pittsburgh. Find a little winter magic beyond your doorstep.*

This story helps Pittsburgh-area readers explore where they might find a white Christmas and think about the snowy experience they want. It combines a national station map, a comparison of eight cities, two additional charts about snow depth and new snowfall, and a comparison of nearby locations.

The project began with my own excitement about snow, having grown up somewhere it was rare. The final story connects that personal motivation to a practical question: how can someone starting in Pittsburgh identify places worth exploring without assuming that a longer trip will necessarily offer better chances?


# Changes made since Part II

The Part II draft used three visualizations to move from a national view to selected cities and then to nearby alternatives. I retained that overall direction and the personal introduction because interview participants responded positively to the opening and the flow. The main revision was to expand the story from “Where is snow more likely?” to “What kind of snowy experience are you looking for?” This addressed the instructor’s suggestion to add another layer of useful information rather than another ranking of the same probabilities.

I added a new section, **“Choose Your Snow,”** between the city comparison and the nearby-location section. It contains two new visualizations using NOAA’s Daily Climate Normals. The first compares the probabilities of at least 1, 3, 5, and 10 inches of snow on the ground. The second compares snow already on the ground with new daily snowfall. Keeping the same eight cities makes these additional comparisons easier to follow. The new section shows why a place with relatively high chances of a white landscape may not offer equally high chances of deep snow or fresh snowfall.

I also made the selection of locations more transparent. Before the city chart, I added short groups explaining the roles of nearby cities, farther northern examples, western and central New York cities, and New York City as a lower-probability contrast. In the nearby section, I explained Pittsburgh as the starting point, Cleveland as a familiar comparison, and Laurel Summit and Titusville as examples that combine shorter straight-line distances with higher historical probabilities. These explanations frame the locations as selected comparisons rather than a comprehensive ranking of the best destinations.

The following feedback guided the final revisions:

| Feedback from Part II and the instructor | Response in the final story |
| --- | --- |
| The story needed another layer of information. | Added “Choose Your Snow” and two charts that distinguish snow depth from new snowfall. |
| The reason for choosing eight cities was unclear. | Added a grouped explanation before the city comparison, identifying what each group contributes. |
| The scatterplot’s message and highlighted points needed clearer framing. | Used a takeaway-focused title and a subtitle naming the comparison; explained the roles of Pittsburgh, Cleveland, Laurel Summit, and Titusville in the nearby section. |
| Readers depended too much on surrounding prose. | Used descriptive chart titles, subtitles, visible values, and interpretation notes to make the comparisons easier to understand. |
| The final invitation was not explicit enough. | Revised the ending to ask readers to choose a place, invite someone, and check the forecast, snow conditions, and route. |

The final wording does not reproduce every title proposed in Part II. For example, the scatterplot uses **“Higher odds do not always require a longer trip,”** with a more specific subtitle explaining the Cleveland comparison. I treated the proposed revisions as design directions and adjusted the wording to fit the finished narrative.

Before the classroom presentation, I also revised the Tableau embeds and the space allocated to the new charts. Narrow layouts made the tables and labels difficult to read, so I placed the new comparisons in wider, separate blocks and adjusted their display dimensions. After presenting, I added a **section navigation index at the top of the Shorthand page**. This was the only post-presentation change: it allows readers to jump to a topic or return to a chart without scrolling through the entire story again.


## The audience

The primary audience remains Pittsburgh-area students and residents who enjoy snow and are considering a Christmas outing or trip. They do not need a background in climate statistics. Their main questions are likely to be where to look, whether a nearby option is worth considering, and what kind of snow they might find. I therefore kept the tone inviting and used familiar place names before introducing less familiar weather-station locations.

The three graduate-student interviews in Part II helped identify where the draft required too much interpretation. One participant wanted a clearer scatterplot takeaway and more purposeful highlights. Another asked why the eight cities had been selected and suggested moving explanations closer to the graphics. A third liked the introduction but wanted a stronger closing invitation. These were small, informal interviews, so I used them to identify specific reading difficulties rather than treating them as representative of all Pittsburgh residents.

The final revisions respond to those needs through clearer comparisons, short explanations of location selection, and a more direct ending. The new snow-experience section also gives readers a choice based on their own interests: a snowy walk, a deeper covering, or fresh snowfall. At the same time, I kept the scope realistic. The story supports an initial shortlist; it does not provide a weather forecast, a complete itinerary, or a guarantee that a location will be easy to reach.


## Final design decisions

**Give each chart a different job.** The national map establishes geographic context, the horizontal bars support precise city comparisons, and the distance scatterplot lets readers consider proximity and probability together. The two added charts answer different questions: the heatmap reveals how probabilities change across snow-depth thresholds, while the paired bars compare ground snow with new snowfall. This expanded the story without simply repeating the original city ranking.

**Use a consistent visual language while preserving meaningful differences.** Blue connects the charts to the winter theme, and light-to-dark shading represents ordered probabilities. Pittsburgh remains a visible reference in the city comparison. In the scatterplot, distinct highlight colors identify the baseline, the city benchmark, and the two nearby examples, while muted background points preserve the broader context. In the snowfall comparison, color distinguishes the two types of snow conditions. I used titles, labels, and legends alongside color so that the reader does not have to interpret color alone.

**Keep the new comparisons statistically distinct.** The snow-depth thresholds overlap: a day with at least 10 inches also meets the lower thresholds. Ground snow and new snowfall can also occur together. I therefore did not present either comparison as parts of a whole. The captions explain these definitions and distinguish the Daily Climate Normals estimates around Christmas from the original Christmas Day comparison. They also note that the estimates represent individual stations, that available years vary, and that Erie’s snow-depth estimates are provisional.

**Treat page layout as part of chart design.** A chart that looked readable in Tableau did not always remain readable when embedded in Shorthand. I tried different dimensions and layouts, including an overall scaling approach that made the text too small. That experience showed me why display size, surrounding text, and the space occupied by legends need to be considered together. The final navigation index addresses a different part of usability: helping readers find and revisit sections within a longer story.


## References

Data-source and interpretation notes appear with the visualizations and at the end of the Shorthand story. Photographs have linked creator and platform credits in the story. The references below bring the main sources together for readers reviewing the project’s development.

### Data and methods

- NOAA National Centers for Environmental Information. *Christmas Day Snow Statistics, 1991–2020.* [Original spreadsheet download page](https://www.ncei.noaa.gov/media/3501). Used for the original white Christmas comparisons.
- NOAA National Centers for Environmental Information. *U.S. Climate Normals.* [Dataset overview and documentation](https://www.ncei.noaa.gov/products/land-based-station/us-climate-normals).
- NOAA National Centers for Environmental Information. *Daily Climate Normals, 1991–2020.* [Dataset access](https://www.ncei.noaa.gov/access/search/datasets/normals-daily-1991-2020/) and [daily-normal documentation](https://www.ncei.noaa.gov/pub/data/cdo/documentation/normals-daily-1991-2020_documentation.pdf). Used for the snow-depth and new-snowfall comparisons.
- NOAA National Centers for Environmental Information. *Are You Dreaming of a White Christmas?* [Background article](https://www.ncei.noaa.gov/news/white-christmas).
- Tableau. *Spatial Functions.* [Documentation](https://help.tableau.com/current/pro/desktop/en-us/functions_functions_spatial.htm). Reference for calculating straight-line distances between station coordinates.

### Photography

- Ylanite Koppens. Snowman photograph. [Original image on Pexels](https://www.pexels.com/photo/shallow-focus-photo-of-a-cute-snowman-7682430/).
- Roberto Nickson. Christmas village photograph. [Original image on Unsplash](https://unsplash.com/photos/christmas-village-wallpaper-5PQn41LFsQk).
- Jill Wellington. Snow-covered pine photograph. [Original image on Pexels](https://www.pexels.com/photo/snow-covering-pine-tree-3334585/).

Image-use terms are available through the [Pexels License](https://www.pexels.com/license/) and the [Unsplash License](https://unsplash.com/license). The photographs provide atmosphere and section transitions; they are not evidence of conditions at the weather stations being compared.


## AI acknowledgements

I used ChatGPT to help organize ideas and interview feedback, develop and revise English narrative text, suggest chart titles and annotations.


# Final thoughts

The most important lesson was that adding information is useful only when it answers a new question for the audience. The additional charts changed the story from a comparison of snowy places into a more personal choice about the experience a reader wants. I also learned that explaining why a location is highlighted can matter as much as making the highlight visually noticeable.

The interviews showed me that a chart’s intended message is not always obvious to someone seeing it for the first time. Clear titles, visible comparisons, and short selection explanations helped connect the visualizations to the story.

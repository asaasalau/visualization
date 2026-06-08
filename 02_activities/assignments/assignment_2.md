# Data Visualization

## Assignment 2: Good and Bad Data Visualization

### Requirements:

- Data visualizations are important tools for communication and convincing; we need to be able to evaluate the ways that data are presented in visual form to be critical consumers of information 
- To test your evaluation skills, locate two public data visualizations online, one good and one bad  
    - You can find data visualizations at https://public.tableau.com/app/discover or https://datavizproject.com/, or anywhere else you like! 
- For each visualization (good and bad):  
    - Explain (with reference to material covered up to date, along with readings and other scholarly sources, as needed) why you classified that visualization the way you did.
      ```
        Discussions below will be based off the 3 points mentioned in lecture that governs a good vs bad visualization: aesthetic, substantive and perceptual.

        GOOD EXAMPLE: https://public.tableau.com/views/NewYorkAirbnbTravellerGuide/HomePage?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link
        Aesthetic - The dashboard uses a monochromatic color scheme throughout that reflects Airbnb's brand identity, making it vusually appealling and giving it visual coherence. The layout also follows a clear grid in which there are summary cards across the top, two charts in the middle0left and a map anchoring the right side - each panel serves one purpose and does not compete with the others. 
        Substantive - The dashboard accurately represents its data across 4 panels. The KPIs are presented as single honest numbers without misleading rounding or framing. The bar chat for listings by neighborhood group uses a common baseline and proportional bar lengths showing that Manhattan and Brooklyn visibly dominate, which is consistent with its known Airbnb distribution in NYC. The donut chart showing room type distribution is accurately labelled with percentages that sum to 100%, avoiding a common error in pie charts where they do not add up. The map uses dot density to show listing locations which directly corresponds to the density of listings. 
        Perceptual - Bar length was used as one of the most perceptually accurate ways for comparing quantities, and it is correctly used here for neighborhood comparison. The donut chart also works great here because there are only 3 categories with clearly labelled percentages so the viewer does not need to judge the arc angles on their own. The map is also immediately readable with clusters of red dots around Manhattan and Brooklyn being visible without a need to read any labels. Overall, the cognitive load is load as a viewer unfamiliar with the data can orient themselves and understand within seconds what the visualization is presenting. 

        BAD VISUALIZATION - https://public.tableau.com/views/CovidDashboardsforWebsite/COVIDDashboardforBOR?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link
        Aesthetic - This dashboard has a black background with white text which creates harsh contrast that strains readability and there is no consistent visual hierarchy. It's hard to follow which section to read first because all sections are competing equally for attention with identical border style and weight font. The bar chart at the bottom is significantly smaller than the empty panels above it, making the panel visually heavy to the static number displays above. White space is also wasted inside large empty cells.
        Substantive - The dashboard presents numbers without context, which undermines its value. The figure showing "1 PCR test completed" gives the reader very little information without a baseline or trend. Vaccination percentages are also only shown for those who reported, making the information inaccurate to the entire population. 
        Perceptual - The bar chart performed the worse perceptually as the x-axis labels has date pairs stacked vertically. Its small and dense making it hard to heard to distinguish values. The viewer ends up having the read numbers rather than percieving visual patterns.`
    
      ```
    - How could this data visualization have been improved?  
      ```
        The good visualization can be improved by updating the sidebar icon column on the left as it currently serves no purpose. The map uses a single flat red color for all listings currently, but adding in additional colors for a second variable such as price tier through a color gradient can give the map even more information.

        The bad visualization can be improved by switching the background from black to a white or light grey to reduce contrast. The bar chart should be enlarged to give a more prominent position with wider bars and readable horizontal date labels. As well, the large empty text panels displaying single numbers could be replaced with mini trend charts to give those spaces more analytic value rather than using it as wasted space.

      ```
- Word count should not exceed (as a maximum) 500 words for each visualization (i.e. 
300 words for your good example and 500 for your bad example)

### Why am I doing this assignment?:

- This assignment ensures active participation in the course, and assesses the learning outcomes
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story

### Rubric:

| Component               | Scoring   | Requirement                                                 |
|-------------------------|-----------|-------------------------------------------------------------|
| Data viz classification and justification | Complete/Incomplete | - Data viz are clearly classified as good or bad<br />- At least three reasons for each classification are provided<br />- Reasoning is supported by course content or scholarly sources |
| Suggested improvements  | Complete/Incomplete | - At least two suggestions for improvement<br />- Suggestions are supported by course content or scholarly sources |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 -  2026-06-09`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (assignment_2.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.

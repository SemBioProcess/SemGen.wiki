**Notes from Max's January 4th, 2016 meeting with his sister Loretta Neal, a professional information designer, during which they discussed the Stage UI design.**

 - When a new user starts interacting with the Stage there are no instructions on how to get started. It would be useful to have a text field that provides a "how to get started" message. Also, it would be good to include links to the putative demo videos that Brian will create. Loretta stressed the point that a first impression is key - you want to give the users value in their first experience with the software.

- When a model is loaded on to the Stage it would be helpful if the model node and/or name flashed a green check mark or gave some other indication of success.

- Consider using a non-gray color for the model nodes. Gray is often used to indicate that something is hidden or not available for use.

- Force-directed graph visualizations should be zoomable (important for large models).

- Is there a way to indicate the importance of certain nodes? This could be useful for helping users navigate complex graphs, but I'm not sure how we can quantify the "importance" of a submodel or variable node...

- It would likely be very useful to include a semantics-based checklist for isolating parts of model for visualization. For example, give the user the ability to select one or more processes, entities, submodels, etc., and the visualization updates to only include the parts of the model that involve them. Or the visualization grays out the parts of the model that aren't involved (we should probably give the user both options). This could also be the UI basis for extraction. When the user has selected items in the checklist and identified a submodel model they're interested in extracting , they should be able to extract a new model onto the Stage with one click.

- Consider a thinner font for node labels, but one that is still easy to read

- Consider using a persistent, shorter search bar at the top of the interface. Also, the background behind the search results is transparent - this looks like a mistake. Make it solid or perhaps semi-transparent.

- Consider a persistent navigation toolbar that does not overlap with the model visualizations. Also might consider a toggle-able option for either making the visualization fill all available space on the screen, or keep it from overlapping with the toolbars & buttons in the interface.  

- Use of the hamburger menu icon is apparently quite contentious among the design community.

- Provide titles over the resolution points in the model merging interface along with instructions on how to perform the resolution.

- Use model name field instead of file name for model node labels? Allow renaming of model nodes.
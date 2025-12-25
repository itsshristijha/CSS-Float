#CSS Float & Layout Exercise
This project demonstrates the practical application of the CSS float and clear properties. The exercise involves positioning elements to create a multi-column layout where text wraps around images, and a footer remains correctly positioned at the bottom of the page.

#Learning Objectives
1.Float Property: Learn how to push elements to the left or right of their container to allow text wrapping.

2.Text Wrapping: Observe how block-level elements (like <p>) interact with floated elements (like <img>).

3.Clearance: Use the clear property to prevent elements from "floating up" next to preceding floated elements.

4.Box Model & Display: Practice using inline-block and percentage-based widths to create responsive columns.

#Implementation Details
The project follows three specific layout requirements:

1. Text Wrapping
By applying float: left; to the <img> tags, the paragraph text automatically flows around the images rather than starting below them.

2. Side-by-Side Containers
The main content is split into two sections:

-Cat Div: Floated to the left with an aquamarine background.

-Dog Div: Floated to the right with a coral background.

-Both containers use width: 40%; and display: inline-block; to ensure they fit side-by-side.

3. Footer Positioning
To ensure the footer does not try to squeeze into the empty space next to the floated divs, the clear: both; property is applied. This forces the footer to start only after all floated elements are finished.

#Technical Stack
1.HTML5: Semantic structure including <footer>, <div>, and <p>.

2.CSS3: Internal styling using floats, clears, and basic layout properties.

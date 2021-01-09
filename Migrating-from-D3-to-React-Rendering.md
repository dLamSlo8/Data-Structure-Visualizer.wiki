***This document is meant to explain the reasoning for dropping D3.js entirely in favor of just using React to render our visualization components, as well as provide insight on the requirements for this migration.***

# Reasoning for migration
Our primary use case for D3 was to generate data (e.g. for trees, the positioning information) for the data structures we were using, as well as use D3's data-binding capabilities to draw out our data structures. Knowing this, there are two main reasons we wanted to make the switch from React + D3 to using strictly React.
1. *Our animations, especially with the data structures drawn by D3, were hacky*
   
   Because D3 had drawn the data structures, and we were already using react-spring to handle animating components that weren't a part of such structures, we had trouble animating, for instance, the nodes for our tree data structures. Essentially we needed to mask over the ones drawn by D3 to create the illusion that nodes were actually moving. 

   Ultimately, this is not sustainable in the long run, especially when we'll have multiple data structures in production, all with their own unique animations based on their individual components. We want to continue using react-spring for its smoothness and intuitive hook API

2. *The D3 layout methods weren't optimal for our specific tree structures.*

   It was a necessity for us to accurately visualize, in our case, binary trees and heaps. With D3's tree method, the positioning of the nodes didn't fit our use case. It opted for a general tree structure, and so we would need to provide hacks like putting extra nodes with no value to get the positions to how we want it to look. We're instead going to use our own positioning methods.

# Frontend Requirements
* Must be able to render data structures with just React
* Must be able to animate individual elements within a data structure
   * Must be able to uniquely identify each element within a data structure to make this more seamless
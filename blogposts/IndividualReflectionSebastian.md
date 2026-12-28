
# Individual Reflection – Sebastian Villarroel

## Main Contributions

**AR Project**

- Introduced the project idea and contributed knowledge of geophysical data visualization.
- Developed the initial AR prototype using AR Foundation and ARCore.
- Implemented the logarithmic resistivity colour scale.
- Implemented adjustable station diameters and fixed related interaction issues.
- Showcased the application at my workplace.

**VR Project**

- Set up the initial VR testing environment.
- Contributed to the component mounting system and assembly dependencies.
- Worked on proximity-based grabbing, simulated weight and two-handed component removal.
- Worked on component positioning, colliders and snapping points.
- Contributed to the DevBlog documentation.

## AR Project Reflection

What interested me about the AR project was the possibility of creating a more lightweight and portable version of the geophysical visualization software I had been working on at my workplace. I wanted to see how much we could achieve using AR while also developing something that could potentially be useful in a real-world scenario, which was one of the requirements of the course.

When deciding between marker-based and markerless tracking, I did not personally have a preference for either approach. I think exploring both alternatives helped us better understand what would make sense for the intended use case rather than choosing a technology before fully defining the scope of the product.

Regarding the implementation, I found it useful to develop our own interaction logic at the beginning, as it helped me better understand how things worked before moving towards the XR Interaction Toolkit, which considerably simplified the implementation.

Through my work with geophysical software, I was already familiar with some of the challenges of visualizing large geophysical datasets. However, developing for a mobile device made performance an even more relevant consideration. I liked the decision to combine the layers into a single mesh per station, since detailed layer inspection was not something we were aiming to achieve within the scope of this project.

One of the biggest limitations I personally experienced was not having an Android device. As I use an iPhone, I was unable to test the application on my own device, which sometimes made the development process less convenient and slowed down our progress. This was also an example of how platform-specific limitations can affect development, even when working with a framework such as AR Foundation.

One of the most interesting parts of this project for me was showcasing the result to managers, geophysicists and developers at my workplace. Since the project originated from something I was already working on professionally, it was nice to see that people within the industry also saw potential in the idea. Although it would require additional features to become a more serious product, I believe that what we achieved was enough to demonstrate its potential and fulfil the goal of the project.
## VR Project Reflection

Personally, I initially thought that developing a VR project would be simpler than it actually turned out to be. However, throughout development, I realized how many different aspects need to work together in order to achieve a good VR experience, including the camera, sound, object positioning and interactions.

Although I see unexpected technical challenges as a natural part of software development, there were several things that I initially believed would be straightforward but ended up requiring more time to understand and implement correctly.

For example, working with the XR Interaction Toolkit helped me better understand how interactors and interactables work together, particularly when handling objects that require precise positioning and rotation.

The Blender workshop was also useful for our project, as some of the models we obtained required adjustments before they could be used properly in Unity. Being able to modify their proportions or separate individual parts, such as the side panel of the PC case, made it easier to achieve the interactions we wanted.

I particularly enjoyed experimenting with smaller mechanics that could contribute to the immersion of the game, such as simulated weight and two-handed component removal. Since assembling a computer with only one hand can be quite difficult in real life, I wanted to explore how we could make some of these interactions feel slightly more natural, even though we could not reproduce the actual physical resistance of the components.

As much as we would have liked to implement more realistic mechanics, such as screws and a screwdriver, I think it was important to recognize the amount of time and repetitive debugging that these features could potentially require. The snapping system was a good compromise, as it still allowed us to communicate the main idea behind assembling a computer.

At some point, I also considered introducing a scoring system where players would receive more points for following an appropriate assembly order. Although this never developed into a concrete idea, I think it could have been an interesting alternative to our progressive assembly system.

Overall, one of the most valuable things I learned from the VR project was how relatively small details can have a considerable impact on the overall experience. Both projects allowed me to experiment with XR technology while also understanding the compromises between what we would like to achieve and what is realistic within the available time.

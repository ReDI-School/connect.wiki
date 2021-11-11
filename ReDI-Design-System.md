```
🏗 Writing in progress 🏗
```

# The parts of our System

## GitHub
There are different locations where you can find code components that constitute our Design System. 

1. [Shared Atomic Design Components](https://github.com/talent-connect/connect/tree/master/libs/shared-atomic-design-components/src/lib)
Here there are the foundational components of our systems. Theoretically these should be used across all of ReDI Apps. As the name says thay follow the [Atomic Design](https://atomicdesign.bradfrost.com/table-of-contents/) naming and structure.

2. [redi-connect Components](https://github.com/talent-connect/connect/tree/master/apps/redi-connect/src/components) As you can see these are components that specific for Connect screens, use cases and flows. There are no "Atoms" but instead Molecules, Organisms and Templates.

3. [talent-connect Components](https://github.com/talent-connect/connect/tree/master/apps/redi-talent-pool/src/components) These are the Talent Pool components. There are no Atoms or foundational components as they should all be pulled from the shared ones.

### Our Goal
We aim to unify and reduce as much as possible custom or specific components to achieve excellent consumer experience. Ideally we should have one repository for our components to serve the different Apps. In this way we can enhance scalabilty, reduce duplication of work and focus on User Experience quality.

## Storybook 
[storybook.redi-school.org](https://storybook.redi-school.org/?path=/story/atoms-button--primary) Is a tool we use to display and test our web components. It's a useful way to see how the React components behave and are rendered in the browser.

## Figma
Now we cross the design side of our Design System. Figma is a collaborative design tool we use to design and test our screens, user flows and components libraries. 

In Figma we have 3 main files: 
1. [ReDi Connect Design](https://www.figma.com/file/FdiVVog2MPo5xespiT8C3u/ReDi-Connect-Design)
2. [ReDi Talent Pool Design](https://www.figma.com/file/sYVemslHLl9HDZuSCNDyz0/ReDi-Talent-Pool-Design)
3. ReDi Design System (Being Deprecated)

#### Rebuilding in progress
There is an additional Figma project called [Temporary - New Library Setup](https://www.figma.com/files/project/36977897/Temporary-%E2%80%93-New-libraries-setup?fuid=968809368053643575) in which we are now rebuilding the Figma library and the ReDi Connect Design screens in order to have a 1-1 relationship of how the components behave in code with what we build in design.
The files are currently:
1. [(Beta) ReDi Design System](https://www.figma.com/file/GfnowmD57fFb8IfKqmX0DM/Beta-ReDi-Design-System-V.2)
2. [Relink - ReDi Connect Design](https://www.figma.com/file/A2vduLjdWQKIBqEmQfR0ex/Relinked-%E2%80%93-ReDi-Connect-Design)
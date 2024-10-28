# Flexbox Basics (Cheatsheet and Reference)

```sh
 1. Flex
 2. Flex direction
 3. Layout direction
 4. Justify content
 5. Align item
 6. Align self
 7. Align content
 8. Flex wrap
 9. Flex basis
 10. Flex grow
 11. Flex shrink
 12. Row gap
 13. Column gap
 14. gap
 15. Width and height
 16. Position
 17. The containing block
 18. going deeper (More resources)
 ```

In React Native  `flex`  does not work the same way that it does in CSS.  `flex`  is a number rather than a string, and it works according to the **Yoga** layout engine.

When  `flex`  is a positive number, it makes the component flexible, and it will be sized proportional to its flex value. So a component with  `flex`  set to 2 will take twice the space as a component with  `flex`  set to 1.  

`flex: <positive number>`  equates to  `flexGrow: <positive number>, flexShrink: 1, flexBasis: 0`.

When  `flex`  is 0, the component is sized according to  `width`  and  `height`, and it is inflexible.

When  `flex`  is -1, the component is normally sized according to  `width`  and  `height`. However, if there's not enough space, the component will shrink to its  `minWidth`  and  `minHeight`.

`flexGrow`,  `flexShrink`, and  `flexBasis`  work the same as in CSS. 

Flexbox is designed to provide a consistent layout on different screen sizes.

> **caution**: Flexbox works the same way in React Native as it does in CSS on the web, with a few exceptions. The defaults are different, with `flexDirection` defaulting to `column` instead of `row`, `alignContent` defaulting to `flex-start` instead of `stretch`, `flexShrink` defaulting to `0` instead of `1`, the `flex` parameter only supporting a single number.

Flex will define how your items are going to **“fill”** over the available space along your **main axis** (*Here if the flex direction is in row than the main axis is row and if the flex direction is column than the main axis is column*). Space will be divided according to each element's flex property.

Let's assume an example, where the red, orange, and green views are all children in the container view that has `flex: 1` set. The red view uses `flex: 1` , the orange view uses `flex: 2`, and the green view uses `flex: 3` . **1+2+3 = 6**, which means that the red view will get `1/6` of the space, the orange `2/6` of the space, and the green `3/6` of the space.

## Flex Direction

Flex direction controls the direction in which the children of a node are laid out. This is also referred to as the main axis. The cross axis is the axis perpendicular to the main axis, or the axis which the wrapping lines are laid out in.

 - column (default value)
 - row
 - column-reverse
 - row-reverse

## Layout Direction

Layout direction specifies the direction in which children and text in a hierarchy should be laid out. Layout direction also affects what edge `start` and `end` refer to. By default, React Native lays out with LTR layout direction. In this mode `start` refers to left and `end` refers to right.

- LTR (default value)
- RTL

## Justify Content

justifyContent describes how to align children within the main axis of their container. For example, you can use this property to center a child horizontally within a container with `flexDirection` set to `row` or vertically within a container with `flexDirection` set to `column`.

- flex-start (default value)
- flex-end
- center
- space-betweeen
- space-around
- space-evenly

## Align Item

alignItems describes how to align children along the cross axis of their container. It is very similar to `justifyContent` but instead of applying to the main axis, `alignItems` applies to the cross axis.

- stretch (default value)
- flex-start
- flex-end
- center
- baseline: *Align children of a container along a common baseline. Individual children can be set to be the reference baseline for their parents.*

> **Note**: For `stretch` to have an effect, children must not have a fixed dimension along the secondary axis. In the following example, setting `alignItems: stretch` does nothing until the `width: 50` is removed from the children.

## Align self

alignSelf has the same options and effect as `alignItems` but instead of affecting the children within a container, you can apply this property to a single child to change its alignment within its parent. `alignSelf` overrides any option set by the parent with `alignItems`.

- stretch (default value)
- flex-start
- flex-end
- center
- baseline: *Align children of a container along a common baseline. Individual children can be set to be the reference baseline for their parents.*

## Align Content

alignContent defines the distribution of lines along the cross-axis. This only has effect when items are wrapped to multiple lines using `flexWrap`.

- flex-start (default value)
- flex-end
- stretch (default value when using **Yoga** on the **Web**)
- center
- space-between
- space-around
- space-evenly

## Flex Wrap

The flexWrap property is set on containers and it controls what happens when children overflow the size of the container along the main axis. By default, children are forced into a single line (which can shrink elements). If wrapping is allowed, items are wrapped into multiple lines along the main axis if needed.

When wrapping lines, `alignContent` can be used to specify how the lines are placed in the container.

- wrap
- nowrap

## Flex Basis

flexBasis is an axis-independent way of providing the default size of an item along the main axis. Setting the  `flexBasis`  of a child is similar to setting the  `width`  of that child if its parent is a container with  `flexDirection: row`  or setting the  `height`  of a child if its parent is a container with  `flexDirection: column`.

The  `flexBasis`  of an item is the default size of that item, the size of the item before any  `flexGrow`  and  `flexShrink`  calculations are performed.


## Flex Grow

flexGrow describes how much space within a container should be distributed among its children along the main axis. After laying out its children, a container will distribute any remaining space according to the flex grow values specified by its children.

flexGrow accepts any floating point value >= 0, with 0 being the default value. A container will distribute any remaining space among its children weighted by the children’s  `flexGrow`  values.


## Flex Shrink

flexShrink describes how to shrink children along the main axis in the case in which the total size of the children overflows the size of the container on the main axis.  `flexShrink`  is very similar to  `flexGrow`  and can be thought of in the same way if any overflowing size is considered to be negative remaining space. These two properties also work well together by allowing children to grow and shrink as needed. 

flexShrink accepts any floating point value >= 0, with 0 being the default value (**on the web, the default is 1**). A container will shrink its children weighted by the children’s  `flexShrink`  values.


## Row Gap

rowGap sets the size of the gap (gutter) between an element's rows.


## Column Gap

columnGap sets the size of the gap (gutter) between an element's columns.

## Gap

gap sets the size of the gap (gutter) between rows and columns. It is a shorthand for  `rowGap`  and  `columnGap`.

> **Note**: You can use `flexWrap` and `alignContent` along with `gap` to add consistent spacing between items.

## Width and Height

The  `width`  property specifies the width of an element's content area. Similarly, the  `height`  property specifies the height of an element's content area.

Both  `width`  and  `height`  can take the following values:

- auto (default value)
- pixels
- precentage

## Position

The  `position`  type of an element defines how it is positioned relative to either itself, its parent, or its containing block.

-   `relative`  (**default value**) By default, an element is positioned relatively. This means an element is positioned according to the normal flow of the layout, and then offset relative to that position based on the values of  `top`,  `right`,  `bottom`, and  `left`. The offset does not affect the position of any sibling or parent elements.
    
-   `absolute`  When positioned absolutely, an element doesn't take part in the normal layout flow. It is instead laid out independent of its siblings. The position is determined based on the  `top`,  `right`,  `bottom`, and  `left`  values. These values will position the element relative to its containing block.
    
-   `static`  When positioned statically, an element is positioned according to the normal flow of layout, and will ignore the  `top`,  `right`,  `bottom`, and  `left`  values. This  `position`  will also cause the element to not form a containing block for absolute descendants, unless some other superceding style prop is present (e.g.  `transform`). This allows  `absolute`  elements to be positioned to something that is not their parent. Note that  **`static`  is only available on the New Architecture**.

## The Containing Block

The containing block of an element is an ancestor element which controls its position and size. The way containing blocks work in React Native is very similar to how they work on the web, with some simplifications due to the lack of some web features.

The  `top`,  `right`,  `bottom`, and  `left`  values of an absolutely positioned element will be relative to its containing block.

Percentage lengths (e.g.:  `width: '50%'`  or  `padding: '10%'`) applied to absolutely positioned elements will be calculated relatively to the size of its containing block. 

For example, if the containing block is 100 points wide, then  `width: 50%`  on an absolutely positioned element will cause it to be 50 points wide.

The following list will help you determine the containing block of any given element:

-   If that element has a  `position`  type of  `relative`  or  `static`, then its containing block is its parent.
-   If that element has a  `position`  type of  `absolute`, then its containing block is the nearest ancestor in which one of the following is true:
    -   It has a  `position`  type other than  `static`
    -   It has a  `transform`


## Going Deeper (More resources)

- Flexbox basic revision from **Wix Engineers**: https://medium.com/wix-engineering/the-full-react-native-layout-cheat-sheet-a4147802405c
- Playground (Better understanding of flexbox with **Yoga**): https://www.yogalayout.dev/playground
- Playground (Props that control layout): https://reactnative.dev/docs/layout-props






### End
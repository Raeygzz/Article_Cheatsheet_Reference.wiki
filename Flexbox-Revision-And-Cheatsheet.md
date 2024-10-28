# Flexbox Basics (Cheatsheet and Reference)

Flexbox is designed to provide a consistent layout on different screen sizes.

> **caution**: Flexbox works the same way in React Native as it does in CSS on the web, with a few exceptions. The defaults are different, with `flexDirection` defaulting to `column` instead of `row`, `alignContent` defaulting to `flex-start` instead of `stretch`, `flexShrink` defaulting to `0` instead of `1`, the `flex` parameter only supporting a single number.

Flex will define how your items are going to **“fill”** over the available space along your **main axis** (*Here if the flex direction is in row than the main axis is row and if the flex direction is column than the main axis is column*). Space will be divided according to each element's flex property.

Let's assume an example, where the red, orange, and green views are all children in the container view that has `flex: 1` set. The red view uses `flex: 1` , the orange view uses `flex: 2`, and the green view uses `flex: 3` . **1+2+3 = 6**, which means that the red view will get `1/6` of the space, the orange `2/6` of the space, and the green `3/6` of the space.

## Flex direction

Flex direction controls the direction in which the children of a node are laid out. This is also referred to as the main axis. The cross axis is the axis perpendicular to the main axis, or the axis which the wrapping lines are laid out in.

 - column (default value)
 - row
 - column-reverse
 - row-reverse

## Layout direction

Layout direction specifies the direction in which children and text in a hierarchy should be laid out. Layout direction also affects what edge `start` and `end` refer to. By default, React Native lays out with LTR layout direction. In this mode `start` refers to left and `end` refers to right.

- LTR (default value)
- RTL

## Justify content

justifyContent describes how to align children within the main axis of their container. For example, you can use this property to center a child horizontally within a container with `flexDirection` set to `row` or vertically within a container with `flexDirection` set to `column`.

- flex-start (default value)
- flex-end
- center
- space-betweeen
- space-around
- space-evenly

## Align item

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








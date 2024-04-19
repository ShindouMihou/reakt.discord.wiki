Reakt.Discord has multiple concepts and mechanics that one should understand before delving into the framework. It is important to understand these to avoid encountering weird bugs and misunderstandings with the framework. Among the many concepts, we will primarily be discussing these important topics here:
1. Reactivity
2. Incremental Renders
3. Component Memory

# Reactivity

To understand Reakt.Discord, one has first to understand the concept of Reactivity. For most web developers, this is a simple concept to understand. Reactivity refers to the ability of the application to react to changes in data, in our case, that is the ability to react to changes in states.

- A **view** refers to the canvas that is created, or in our case, the embed, the buttons, the select menus, and the text that was sent to the user.
- A **state** refers to either a `Writable` or a `ReadOnly` whose value may change and will cause the view to be re-created, or re-rendered and updated to the user.
- A **hook** refers to a specific action that is acted on a specific event, such as when a part of the view appears or is removed. 
- A **component** refers to a specific part of the view that contains one or more of either an embed, message component such as a button, or text. It will also have its own various variables, states, and hooks.
- A **prop** refers to a parameter that is passed onto the component, in other words, it is data that is passed into a component.

In Reakt.Discord, all states created using the context methods, such as a component's `writable` method or the `Reakt`'s `writable` method itself, will cause the view to be re-created. This is the reactivity in itself, the act of recreating the canvas that was created to show a new canvas based on the current properties (states).

When the view is re-created, all component instances are re-created from scratch, which means that all hooks of all components are restarted, all states are reset to default and the view of the component is reset, but this is solved through a concept called Component Memory, which will be discussed later on.

Additionally, another important concept to understand that will be used in later sectors is **High-level** and **Low-level components** which indicates the importance a component has when it comes to re-rendering:
- **High-level Components** are considered the ground-level depth components, and these are components that are directly invoked in the view's `render` method. When you call a component, such as `Embed` into your `event.R`'s `render` method, that `Embed` is considered a high-level component. A high-level component will be used as a basis for the `diffing` comparison during a re-render to help with incremental renders.
-  **Low-level Components** are considered the unknown depth components. These components are components rendered inside another component, for example, we can have a component that renders a `Embed`, and that `Embed` inside that component is considered a low-level component. This is important to know as **low-level components are not considered in incremental renders**.
# Incremental Renders

Recreating the entire canvas can be expensive and unnecessary, especially when components have various hooks that perform requests to various APIs and other heavy tasks. As such, incremental renders are needed to help circumnavigate that issue.

Incremental Renders is a simple concept. When a state changes its values, the Reakt renderer performs what is called a "diffing" task which will compare the previous and currently re-rendered view's high-level components. As indicated in the previous section, a high-level component is those components that are rendered inside the primary `render` method (`event.R`'s `render`) while a low-level component is those components rendered inside another component's `render` method.

The "diffing" task is unable to dive two layers deep into its comparison as components may need to perform its hooks to be fully re-rendered, as such, the diffing task compares between the high-level components to see whether any of the components need to change. For the diffing task to understand when a component needs to change, it looks for an exact component match in terms of state values, keys, component qualified name and props, if it cannot find an exact component match, then it will render the component.

To visualize this, let us say that we have a component called `Comp1` that has a writable prop called "value":
```kotlin
var value by writable(0)
render {
  Comp1("value" to 0)
}
```

Now that `value` is incremented by some magic method, which means that the `value` prop has changed in the component. The diffing task simply performs the following visualized task:
```
[Old View]
Comp1: [qualifiedName="pw.mihou.Comp1"; value=0]

[New View]
Comp1: [qualifiedName="pw.mihou.Comp1"; value=1]

[Comparison]
Old View's Comp1 == New View's Comp1
-> qualifiedName == qualifiedName # true
-> value == value # false
-> false

[Results]
New View's Comp1 will render completely since there is no exact component match.
```

In the comparison between props and states, all states (`Writable` and `ReadOnly`) will internally have a partner prop that will contain its value when the component is initialized. It is used to compare whether the state has changed or not, enabling us to perform an incremental render.

If an exact component match is found, then the renderer will simply skip re-rendering and will reuse the already rendered view of the exact component match, allowing us to reserve memory and stop us from performing the hooks unnecessarily.

However, there is another question that will surely come up in some readers' minds, and that is can a component recovers its previously declared references and states that were declared in the component, and this is where the next section comes in.

# Component Memory

As Reakt ends up recreating the component instance once more every render, components need to persist memory when re-rendering. Reakt solves this problem by baking `sessions` into components and having the `diffing` task bring over this `session` to the newly created component when their `hashCode` matches.

A `hashCode` of a component is created by adding the hash codes of all the props, including states (but only their instances, not their values). This hash code along with the qualified name is used to identify the component during a re-render. Additionally, a special prop called `%key` can also be used to uniquely identify the component when it re-renders. 

By comparing the `hashCode` or its `%key` prop, we can effectively transfer `session` from the old component to the newly created component instance, allowing the component to recover its memory.

In a `session`, there exists a `writable` and a `ref` which are fundamentally the same:
- A `ref` refers to a `reference` which is simply a `Writable` that doesn't cause a re-render to occur. Simply say, it's a `Writable` that one can subscribe, to and listen for changes, but doesn't cause reactivity.
- A `writable` refers to a state that will cause reactivity when the value changes.

We use `ref` to store values that need to be persisted between re-renders, such as `Job`s that need to be canceled when a specific `Writable` re-renders, or anything that needs to be persisted but shouldn't cause reactivity when its value changes.

We use `writable` to store values that need to be persisted between re-renders and cause reactivity when its value changes.

You can see both `ref` and `writable` being used in the [`ConfirmationMenu`](https://github.com/ShindouMihou/nexus.entour/blob/features/reakt.discord/src/main/kotlin/pw/mihou/entour/react/components/ConfirmationMenu.kt) component of `nexus.entour` wherein `ref` is used to hold the timeout `Job` that is canceled and recreated whenever the component's `state` is `PENDING`.
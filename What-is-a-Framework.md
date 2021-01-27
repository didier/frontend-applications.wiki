# Frameworks in JavaScript

In the past few years, the definition of 'framework' and 'library' within the JavaScript ecosystem has varied in meaning, and different groups interpret the word in different ways.

In my own opinion: a library is something that can be imported as its own 'piece of the puzzle' (like D3), and a framework is a foundational architecture for building complex user interfaces.

## Svelte: cybernetically enhanced web apps

That said, Svelte [_my preferred option, and what I've chosen to use in this project_] technically isn't either of those. Svelte considers itself a compiler — something that builds and optimizes written code into machine-readable output. Because it's a compiler, it's fast. Really fast. In fact, Svelte usually outperforms common frameworks by a mile. If you want to find out how, I strongly suggest watching [this talk by Rich Harris on Svelte's unique approach to Reactivity in modern JavaScript.](https://www.youtube.com/watch?v=AdNJ3fydeao)

But Svelte benefits from the best of both worlds. If you've worked with a framework before, Svelte will feel like a breath of fresh air, yet still familiar. You build out your components using simple, declarative HTML. Reactivity is as simple as reassigning a variable, as opposed to React's `useState()`and `setState`, for example.

```svelte
<script>
  let count = 0;

  function increment() {
    count++; // or count = count + 1
  }
</script>

<button on:click={increment}>{count}</button>
```

This is all that's needed to update a value in Svelte.
As you can image, this makes your life as a developer a lot simpler, since you simply need to **write less code** to create your applications.

If we can assume that more code = more bugs, and more bugs = more code, then we can assume more code = more code.
By writing _less_ code, we create less bugs. This makes us as developers happy, but also hugely benefits the users. Less code means applications are faster, even on low-end systems, and less bugs mean less frustrated users.

## If this is starting to sound like a sales pitch, don't worry. Keep reading.

Now that I've covered a couple of benefits of using Svelte, I'll go over a few reasons why you might not want to pick it as your first option yet. First of all, Svelte is still relatively young. That means not too many companies are using it yet, and learning something like React will in the short time be more likely to net you a job.

The ecosystem of Svelte also isn't as big as compared to Vue or React. Popular UI libraries or reusable component packages might not be compatible (yet), so Svelte will be a bit more do-it-your-self depending on your area of work. [As far as data visualisation is considered, however, Svelte shines. It's hugely popular amongst the dataviz community.](https://www.youtube.com/watch?v=gvvVzyDglzc&list=PL8bMgX1kyZTgFJrYW-_rJdL5v-LlCAQAr&index=2)

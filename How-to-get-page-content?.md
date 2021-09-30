## Exmaple

- directorypost2.md

```markdown
---
title: directioryClassifierTestB
summary: directioryClassifierTestB's summary.
created: 2021-09-23
tags:
  - tagB
  - tagC
---

context

<svelte:head>
  <title>DirectoryPost2</title>
  <meta tag="123"/>
</svelte:head>

<style>
p {
  font-size: 24px;
}

</style>
```

## Endpoint 

```ts
import { getPage } from 'sveltekit-svxutils';
import { SourcePage, SourcePageContext } from 'sveltekit-svxutils';

export const get = async () => {
  let page : SourcePage= await getPage(`/_posts/directorypost2`);
  let context : SourcePageContext = page.render()


  return {
    status: 200,
    body: {
      page,
      context
    }
  };
};
```

Print: 
```js
{
  page: {
    frontMatter: {
      title: 'directioryClassifierTestB',
      summary: "directioryClassifierTestB's summary.",
      created: '2021-09-23T00:00:00.000Z',
      tags: [Array]
    },
    sourcePath: '/docs/_posts/directorypost2.md',
    indexPath: '/_posts/directorypost2',
    render: [Function (anonymous)],
    slugKey: 'directorypost2'
  },
  context: {
    html: '\n\n<p class="s-Xt90YN1j_V3z">context</p>',
    css: {
      code: 'p.s-Xt90YN1j_V3z{font-size:24px}.s-Xt90YN1j_V3z{}',
      map: null
    },
    head: '<title>DirectoryPost2</title><meta tag="123" class="s-Xt90YN1j_V3z" data-svelte="svelte-18qddj3">',
    style: '<style>p.s-Xt90YN1j_V3z{font-size:24px}.s-Xt90YN1j_V3z{}</style>'
  }
}
```

## Page

```svelte
<script context="module" lang="ts">
  import type { Load } from "@sveltejs/kit";
  import type { SourcePage, SourcePageContext } from "sveltekit-svxutils";
  export const load : Load = async ( { fetch } ) => {
    let res = await fetch('./test.json')
    if (res.ok) {
      let { page, context } = await res.json();
      return {
        status: 200, props: { page, context }
      };
    }

    return {
      status: 500 
    }
  }
</script>

<script lang="ts">
  export let page: SourcePage;
  export let context: SourcePageContext;
</script>

<h1> {page.frontMatter.title} </h1>

<svelte:head>
{@html context.head}
</svelte:head>


{@html context.html}

{@html context.style}

```
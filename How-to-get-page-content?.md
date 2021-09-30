#### Exmaple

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

export const get = async () => {
  let page = await getPage(`/_posts/directorypost2`);

  return {
    status: 200,
    body: {
      page,
      context: page.render()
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




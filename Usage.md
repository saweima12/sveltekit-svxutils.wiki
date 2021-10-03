- Directory Structure

```
.
├── docs
│   └── _posts 
│       ├── 2021-09-16-directorypost1.md
│       ├── 2021-09-17-note.md
│       ├── 2021-09-18-note.md
│       └── directorypost2.md
└── src 
    └──site.config.js
```

- site.config.js
```js
const config = {
  title: 'BlogSite',

  classifier: [
    { id: 'post', params: { path: '/_posts/' }, type: 'directory' },
    { id: 'tag', params: { keys: ['tag', 'tags'] }, type: 'frontmatter' }
  ]
};

export default config;
```

## siteConfig

```ts
import { siteConfig } from 'sveltekit-svxutils';

const config = await siteConfig();
console.log(config);
```

Print：
```js
{
  title: 'BlogSite',
  classifier: [
    { id: 'post', params: { path: '/_posts/' }, type: 'directory' },
    { id: 'tag', params: { keys: ['tag', 'tags'] }, type: 'frontmatter' }
  ]
}
```

## classifiedSet(classifierId)

Get classified page set.

### DirectoryClassifier

type: directory => DirectoryClassifierHandle
```ts

import type { DirectoryClassifierResult } from 'sveltekit-svxutils';
import { classifiedSet } from 'sveltekit-svxutils';

const _posts: DirectoryClassifierResult = await classifiedSet("post");
console.log(_posts)
```

Print: 
```js
{
  pages: [
    {
      frontMatter: [Object],
      sourcePath: '/docs/_posts/2021-09-16-directorypost1.md',
      indexPath: '/_posts/directorypost1',
      render: [Function: render],
      slugKey: 'directorypost1'
    },
    {
      frontMatter: [Object],
      sourcePath: '/docs/_posts/2021-09-18-note.md',
      indexPath: '/_posts/2021-09-18-note',
      render: [Function: render],
      slugKey: 'note'
    },
    ...
  ]
}

```

### FrontMatterClassifierHandle

type: frontmatter => FrontMatterClassifierHandle

```ts
import type { FrontMatterClassifierResult } from 'sveltekit-svxutils';
import { classifiedSet,  } from 'sveltekit-svxutils';

const _tags: FrontMatterClassifierResult = await classifiedSet("tag");
console.log(_tags)
```

Print:
```js
{
  tagA: [
    {
      frontMatter: [Object],
      sourcePath: '/docs/_posts/2021-09-16-directorypost1.md',
      indexPath: '/_posts/directorypost1',
      render: [Function: render],
      slugKey: 'directorypost1'
    },
  ],
  tagC: [
    {
      frontMatter: [Object],
      sourcePath: '/docs/_posts/2021-09-16-directorypost1.md',
      indexPath: '/_posts/directorypost1',
      render: [Function: render],
      slugKey: 'directorypost1'
    },
  ],
  tagB: [
    {
      frontMatter: [Object],
      sourcePath: '/docs/_posts/directorypost2.md',
      indexPath: '/_posts/directorypost2',
      render: [Function: render],
      slugKey: 'directorypost2'
    }
  ]
}
```

## getPage(indexKey, slugMatchFunc? )

```ts
  import { getPage, SourcePage } from 'sveltekit-svxutils';

  let indexPage = await getPage(`/_posts/directorypost2`);
  // get by slugName
  let slugPage = await getPage('note');

  // get by slugName & use match.
  let matchPage = await getPage('note', (page: SourcePage) => {
    let date = new Date(page.frontMatter.created);
    return date.getFullYear() == 2021 && date.getMonth() + 1 == 9 && date.getDate() == 18;
  });

  console.log("indexPage:", indexPage )
  console.log("normalPage:", slugPage)
  console.log("matchPage:", matchPage)
```

Print:
```js
indexPage: {
  frontMatter: {
    title: 'directioryClassifierTestB',
    summary: "directioryClassifierTestB's summary.",
    created: '2021-09-23T00:00:00.000Z',
    tags: [ 'tagB', 'tagC' ]
  },
  sourcePath: '/docs/_posts/directorypost2.md',
  indexPath: '/_posts/directorypost2',
  render: [Function: render],
  slugKey: 'directorypost2'
}
normalPage: {
  frontMatter: {
    title: '0917-noe',
    tags: [ 'tagA', 'tagC' ],
    created: 2021-09-17T00:00:00.000Z
  },
  sourcePath: '/docs/_posts/2021-09-17-note.md',
  indexPath: '/_posts/2021-09-17-note',
  render: [Function: render],
  slugKey: 'note'
}
matchPage: {
  frontMatter: { title: '0918-note', created: 2021-09-18T00:00:00.000Z },
  sourcePath: '/docs/_posts/2021-09-18-note.md',
  indexPath: '/_posts/2021-09-18-note',
  render: [Function: render],
  slugKey: 'note'
}
```
## pageMap()

```ts
import { pageMap } from 'sveltekit-svxutils';
const _pathMap = await pageMap();
console.log(_pathMap)
```

Print:
```js
{
  '/_posts/directorypost1': {
    frontMatter: {
      title: 'directioryClassifierTestA',
      summary: "directioryClassifierTestA's summary.",
      tags: [Array],
      indexPath: '/_posts/directorypost1',
      created: 2021-09-29T06:29:06.417Z
    },
    sourcePath: '/docs/_posts/2021-09-16-directorypost1.md',
    indexPath: '/_posts/directorypost1',
    render: [Function: render],
    slugKey: 'directorypost1'
  },
  ...
}

```

## slugMap()

```ts
import { pageMap, slugMap } from 'sveltekit-svxutils';
const _slugMap = await slugMap();
console.log(_slugMap)
```

```js
{
  directorypost1: [
    {
      frontMatter: [Object],
      sourcePath: '/docs/_posts/2021-09-16-directorypost1.md',
      indexPath: '/_posts/directorypost1',
      render: [Function: render],
      slugKey: 'directorypost1'
    }
  ],
  note: [
    {
      frontMatter: [Object],
      sourcePath: '/docs/_posts/2021-09-17-note.md',
      indexPath: '/_posts/2021-09-17-note',
      render: [Function: render],
      slugKey: 'note'
    },
    {
      frontMatter: [Object],
      sourcePath: '/docs/_posts/2021-09-18-note.md',
      indexPath: '/_posts/2021-09-18-note',
      render: [Function: render],
      slugKey: 'note'
    }
  ],
  directorypost2: [
    {
      frontMatter: [Object],
      sourcePath: '/docs/_posts/directorypost2.md',
      indexPath: '/_posts/directorypost2',
      render: [Function: render],
      slugKey: 'directorypost2'
    }
  ]
}
```
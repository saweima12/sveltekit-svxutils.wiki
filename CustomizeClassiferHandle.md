# CustomClassifer

- sveltekit-svxutils/classifier

package provide two interface.

```ts
export interface ClassifierOptions<Locals = Record<string, any>> {
    id: string;
    type: ClassifierType;
    params: Locals;
}
export interface ClassifierHandle<Locals = Record<string, any>, Result = Record<string, any>> {
    (input: {
        options: ClassifierOptions<Locals>;
        pages: Array<SourcePage> | any;
    }): Promise<ClassifierHandleResult<Result>>;
}
```

## Exmaple

- Add ./src/lib/classifier/custom.ts

```ts
import type { SourcePage } from 'sveltekit-svxutils';
import type { ClassifierHandle } from 'sveltekit-svxutils/classifier';

interface CustomClassifierParams {
  path: string 
}

export interface CustomClassifierResult {
  pages: Array<SourcePage>;
}

export const CustomClassifierHandle : ClassifierHandle<
  CustomClassifierParams,
  CustomClassifierResult
> = async ({options, pages}) => {
  let _classifiedPages = [];
  let { id, params } = options;

  console.log(`::: Run CustomClassifierHandle -  ${id} :::`);
  pages.map((page: SourcePage) => {
    const { sourcePath } = page;
    if (!sourcePath.includes(params.path)) return;

    _classifiedPages.push(page);
  });

  return () => ({ pages: _classifiedPages });
}
```

- Add /src/site.config.js

```js
import { CustomClassifierHandle } from "$lib/classifier/custom";

const config = {
  title: "Saweicore Stu.", 
  classifier : [
    { id: "posts", params: { path: "/posts/" }, type: "directory"  },
    { id: "tags", params: { keys: ["tags"] }, type: "frontmatter" },
    { id: "post", params: { path: "/posts" }, type: CustomClassifierHandle }
  ],

}

export default config;
```

- Add endpoint.

```ts
import type { CustomClassifierResult } from '$lib/classifier/custom';
import svxutils from 'sveltekit-svxutils';

export const get = async() => {
  
  const custom : CustomClassifierResult= await svxutils.classifiedSet("custom");
  console.log(custom);
  
  return {
    status:200,
    body: {
      custom
    }
  }
}

```

- Print:
```js
{
  pages: [
    {
      frontMatter: [Object],
      sourcePath: '/docs/posts/2021-09-26-first-page.md',
      indexPath: '/posts/2021-09-26-first-page',
      render: [Function (anonymous)],
      slugKey: 'first-page'
    }
  ]
}

```
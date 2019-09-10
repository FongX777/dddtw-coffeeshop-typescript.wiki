source: https://github.com/google/gts

Google Typescript Style is a linter style for TypeScript, and I think it can improve the quality of the project by
following the rules set by Google.

## Issues

### 1. `no-any` rules

This is the hardest part to get used to. I have to alter many places because the index signature cannot accept
other types except `any`.

However, after searching for reasons for not using `any` type. I began to realize the benefit of `no-any` rule.

* [Avoiding the TypeScript `any` type](https://43081j.com/2019/02/typescript-avoid-using-any)
* [Five tips I wish I knew when I started with Typescript](https://codeburst.io/five-tips-i-wish-i-knew-when-i-started-with-typescript-c9e8609029db)


### 2.`interface` over `type`

https://github.com/microsoft/TypeScript-Handbook/blob/master/pages/Advanced%20Types.md#interfaces-vs-type-aliases

> Because an ideal property of software is being open to extension, you should always use an interface over a type alias if possible.
> On the other hand, if you can't express some shape with an interface and you need to use a union or tuple type, type aliases are usually the way to go.
source: https://github.com/google/gts

Google Typescript Style is a linter style for TypeScript, and I think it can improve the quality of the project by
following the rules set by Google.

## Issues

### 1. `no-any` rules

This is the hardest part to get used to. I have to alter many places because the index signature cannot accept
other types except `any`.

However, after searching for reasons for not using `any` type. I  
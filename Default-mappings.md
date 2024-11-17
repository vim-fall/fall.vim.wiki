
| Key Mapping    | Description                                                         | Plug Mapping                                |
| :------------- | :------------------------------------------------------------------ | :------------------------------------------ |
| `<C-t>`        | Move the cursor of the list component to the first item             | `<Plug>(fall-list-first)`                   |
| `<C-g>`        | Move the cursor of the list component to the last item              | `<Plug>(fall-list-last)`                    |
| `<C-p>`        | Move the cursor of the list component to the previous item          | `<Plug>(fall-list-prev)`                    |
| `<C-n>`        | Move the cursor of the list component to the next item              | `<Plug>(fall-list-next)`                    |
| `<C-u>`        | Move the cursor of the list component up by `&scroll`               | `<Plug>(fall-list-prev:scroll)`             |
| `<C-d>`        | Move the cursor of the list component down by `&scroll`             | `<Plug>(fall-list-next:scroll)`             |
| `<PageUp>`     | Move the content of the list component to the left                  | `<Plug>(fall-list-left)`                    |
| `<PageDown>`   | Move the content of the list component to the right                 | `<Plug>(fall-list-right)`                   |
| `<S-PageUp>`   | Move the content of the list component to the left by `&scroll`     | `<Plug>(fall-list-left:scroll)`             |
| `<S-PageDown>` | Move the content of the list component to the right by `&scroll`    | `<Plug>(fall-list-right:scroll)`            |
| `<C-,>`        | Select the current item in the list component                       | `<Plug>(fall-select)`                       |
| `<C-.>`        | Select all items in the list component                              | `<Plug>(fall-select-all)`                   |
| `<C-j>`        | Select and move the cursor to the next item                         | `<Plug>(fall-select)<Plug>(fall-list-next)` |
| `<C-k>`        | Move the cursor to the previous item and select it                  | `<Plug>(fall-list-prev)<Plug>(fall-select)` |
| `<M-Home>`     | Move the cursor of the preview component to the first line          | `<Plug>(fall-preview-first)`                |
| `<M-End>`      | Move the cursor of the preview component to the last line           | `<Plug>(fall-preview-last)`                 |
| `<M-Up>`       | Move the cursor of the preview component to the previous line       | `<Plug>(fall-preview-prev)`                 |
| `<M-Down>`     | Move the cursor of the preview component to the next line           | `<Plug>(fall-preview-next)`                 |
| `<S-Up>`       | Move the cursor of the preview component up by `&scroll`            | `<Plug>(fall-preview-prev:scroll)`          |
| `<S-Down>`     | Move the cursor of the preview component down by `&scroll`          | `<Plug>(fall-preview-next:scroll)`          |
| `<M-Left>`     | Move the content of the preview component to the left               | `<Plug>(fall-preview-left)`                 |
| `<M-Right>`    | Move the content of the preview component to the right              | `<Plug>(fall-preview-right)`                |
| `<S-Left>`     | Move the content of the preview component to the left by `&scroll`  | `<Plug>(fall-preview-left:scroll)`          |
| `<S-Right>`    | Move the content of the preview component to the right by `&scroll` | `<Plug>(fall-preview-right:scroll)`         |
| `<Tab>`        | Open an action selector to execute an action                        | `<Plug>(fall-action-select)`                |
| `<F1>`         | Open or close the help window                                       | `<Plug>(fall-help)`                         |
| `<S-Home>`     | Go to the previous page in the help window                          | `<Plug>(fall-help-prev)`                    |
| `<S-End>`      | Go to the next page in the help window                              | `<Plug>(fall-help-next)`                    |
| `<F2>`         | Switch to the next matcher in the current picker                    | `<Plug>(fall-switch-matcher-next)`          |
| `<F3>`         | Switch to the next sorter in the current picker                     | `<Plug>(fall-switch-sorter-next)`           |
| `<F4>`         | Switch to the next renderer in the current picker                   | `<Plug>(fall-switch-renderer-next)`         |
| `<F5>`         | Switch to the next previewer in the current picker                  | `<Plug>(fall-switch-previewer-next)`        |

The default mappings are optimized for full keyboard usage, following a design philosophy where list operations are centered around the home row, preview operations are handled near the arrow keys, and other actions are assigned to function keys. Additionally, the default mappings are defined in [`./plugin/fall/mapping.vim`](https://github.com/vim-fall/fall.vim/blob/main/plugin/fall/mapping.vim).
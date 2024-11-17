## Help window

![CleanShot 2024-11-17 at 15 22 12](https://github.com/user-attachments/assets/2479c05c-379f-4001-912a-6b0de9dcf90f)

Press F1 to toggle a help window displaying the key mappings available in the picker. The mappings shown reflect your current configuration.

## Switch extensions

![CleanShot 2024-11-17 at 15 26 04](https://github.com/user-attachments/assets/6cdcc901-7bd4-49fb-8e5c-122e76ee1357)

If a picker supports multiple matchers, sorters, renderers, or previewers, you can switch between them using F2, F3, F4, or F5, respectively.

## Submatch

![CleanShot 2024-11-17 at 15 28 08](https://github.com/user-attachments/assets/35223af8-4975-4a0a-803c-9a90fd4773ee)

Use the **submatch** action to refine search results by sending the filtered candidates to a new picker instance. This new instance can use a completely different set of extensions. For example, you could collect candidates containing “denops” using an rg curator, then filter their names using the fzf matcher in the new picker.

## Action selector

![CleanShot 2024-11-17 at 15 32 40](https://github.com/user-attachments/assets/7b4636dd-9bcf-4ac3-a3ae-f2c4cfbca7a6)

Press TAB to open the Action Selector UI, where you can choose an action to perform. To return to item filtering, simply press Esc.
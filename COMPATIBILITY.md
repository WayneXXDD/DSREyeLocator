# DSR Toolbox compatibility build

Version 2.0.1.11 corrects the native hook declaration reported by Dalamud API 15. Original source: https://github.com/NightmareXIV/DSREyeLocator

The original plugin identity, configuration source and command handlers are retained. The changes are dated in the affected source files. Original authors and license notices remain in place. Complete corresponding source, including the pinned dependency used by the build, is published as source.zip next to the package.

GitHub Actions verifies the compiled hook signatures against the SDK's generated native delegates, preserves the configuration source, and publishes the stable package only after checks pass. Automated checks are not an in-game test.

The ECommons dependency remains pinned at its original revision. Only its MapEffect hook declaration is patched; the callback API and encounter logic are unchanged.

A build compatibility alias explicitly selects Lumina.Excel.ExcelPage in the pinned ECommons QuestDialogueText row. This preserves its original row type when the SDK also defines a native ExcelPage structure.

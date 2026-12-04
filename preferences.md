<<<<<<< HEAD
- GENERAL GUIDANCE, NOT LAWS: all the following preferences should be count as general guidance that should be followed unless a good reason can be given.
- START WITH MAIN FUNCTION: all files should start with a "main" function can quickly be read to understand the logic of the module.
- MINIMAL CODING: do not implement something for the future. If its not used remove it. Do not generalize if not needed. Do not assume that everything has to be handled.
- SKIMABLE CODING: the logic of the code should be skimmable. So not too complex lines and clearly readable logic.
- AVOID IMPORTS IF POSSIBLE: basic packages as json, pandas, numpy etc are fine.
- AVOID INSTALLS/ADDS IF POSSILBE: basic packages as pandas, numpy etc are fine.
- AVOID GLOBAL VARIABLE: do not use global variables. Rather use local constants if only used once, or use "settings-functions" that return the settings that would else be global variables.
- AVOID SHORT FUNCTIONS: avoid very short functions. They may make the lines where they are used more reabable, but they make the file look more complex than it is.
- USE UV: use uv to manage packages (uv add, uv sync etc.)
- USE RUFF AND TY: fix all ruff and ty problems. Do not change ruff.toml, and do not ignore problems unless a reason can be given.
- README: README.md has to at minimum include a consice explaination of how to run the main script with the exact commands.
=======
- STRONG GUIDANCE: the following preferences are strong guidance. If one needs to be broken, ask the reviewer/user/product manager for tips first.
- AVOID WORKAROUNDS: do not add workarounds. Ask the reviewer/user/product manager for tips instead.
- COMPLEMENT RUFF: these preferences complement ruff.toml. Do not repeat what ruff and ty already check.
- START WITH MAIN FUNCTION: if a module has a "main" function, it comes first and reads as an outline of the module. Short steps may be written out, as long as the rest still reads as an outline.
- USE MAIN GUARD: modules with a "main" function end with `if __name__ == "__main__": main()`.
- MINIMAL CODING: do not implement something for the future. If it is not used, remove it. Do not generalize if not needed. Do not assume that everything has to be handled.
- HARDCODE VALUES: do not add arguments, options or config files unless asked for.
- NARROW CHANGES: one feature or fix per commit. Do not change code outside that scope.
- SKIMMABLE CODING: the logic of the code should be skimmable. No complex lines, and clearly readable logic.
- AVOID GLOBAL VARIABLES: use local constants if only used in one place. In small scripts, settings go in main. In larger scripts/apps, or when there are too many inputs, use "settings-functions" that return the settings.
- AVOID SHORT FUNCTIONS: they may make the lines where they are used more readable, but they make the file look more complex than it is. When a function is too complex, split it into significant functions, not small ones.
- APPROVED PACKAGES ONLY: built-in and third-party packages must be on this list: json, pandas, numpy. Ask before adding others.
- USE UV: use uv to manage packages (uv add, uv sync etc.). Dependencies go in pyproject.toml.
- USE RUFF AND TY: fix all ruff and ty problems. Do not change ruff.toml, and do not ignore problems unless a reason can be given.
>>>>>>> fe3482b (refactor: larger revision)

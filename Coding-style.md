---

### THIS PAGE IS OUTDATED, PLEASE REFER TO THE WORKING DOCUMENT ON GOOGLE DOCS:

https://docs.google.com/document/d/1pnBMWcs7K5I0fzLIcbOkn0PUMfVy8S8k8uAZoYBAD3k/edit?pref=2&pli=1

---


For many years Wiremod has had no coding style standard, so it's a bit all over the place, and we've accrued plenty of ugly code. In general, [just follow the Lua style guide](http://lua-users.org/wiki/LuaStyleGuide).

In brief:

```Lua
local CONSTANT_NAMES = "UNDERSCORED_UPPERCASE" -- if a variable should never be changed, it should be named like this
--- minimal comment explaining the purpose of the function,
--- and the types of the arguments if not obvious
function WireLib.CoolFunction(lookup_table, factor) -- CamelCase for globals and field names, underscored_lowercase for locals and arguments
  -- two spaces indentation
  if not lookup_table then return end -- simple if's are allowed on one line
  local t = { "a", "b", "c" }[factor] -- spaces inside table literals, not in [] or ()
  if t == "b" then -- no redundant parentheses in if statements
    print "it's a bee!" -- use paren-less function calls with string and table literals
  end
  local big_list = { -- if a table's given one-element-per-line, the opening brace should be on the same line as the `=`
    "foo",
    "bar",
    "baz", -- and the last element should have a trailing comma
  }
end
```

# Naming

* Constants (whether local or global) should be named in `UNDERSCORED_UPPERCASE`.
* Locals (whether file scope, arguments or otherwise) should be named in `underscored_lowercase`. Lots of existing code uses `dromedaryCamelCase` and that's fine too.
* Globals and fields should be named in `BactrianCamelCase`.
* Files should be named in `underscored_lowercase.lua`. Unless your code is for an entity, weapon or effect, it should be in `lua/wire/client/`, `lua/wire/server/`, or `lua/wire/` (for shared code). If related code will span multiple files then it should probably be in its own subdirectory in one of these.

# Spacing

Indentation in new files should use **two spaces**. When modifying existing files, the old indentation rules should be used.

Your code shouldn't have trailing whitespace or no EOL at the end of file, but your editor shouldn't automatically clean up the entire file and make your diff messy. The diff should only touch the code that's actually relevant.

There should be spaces after commas, between operators and inside `{ curly braces }`, but not inside `(parentheses)` or `[square brackets]`.

# Other stuff

* C-style operators (eg. '!', '&&') and C-style comments ('//') are banned in new code. They're a custom feature of Garry's Mod Lua, and they're ugly.
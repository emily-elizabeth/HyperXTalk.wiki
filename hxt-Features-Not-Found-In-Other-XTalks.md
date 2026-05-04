HyperXTalk, as a fork of LiveCode Community, is adding features and improvements that are not present in the original, or in other XTalk variants. If your hxt project is ported to LiveCode or OpenXTalk, your project may break.
Among those new features are:
* **Support for Dark Mode**
* **Themes**
* **Hint Text for fields**

   `set the hintText of field "username" to "Username"`
* **Obfuscated password fields**

   To make a field a password field:

   `set the passwordField of field "Username" to {true | false} `

   To have the show/hide password toggle

   `set the passwordToggle of field to {true | false}`

   If the toggle button is clicked you get the message

   `passwordToggleClicked`

   So all together

```
      on OpenCard
         set the passswordField of field "password" to TRUE
         set the passwordToggle of field "password" to TRUE
      end OpenCard

      on passwordToggleClicked
         put "User has shown/hidden the password"
      end passwordToggleClicked
```

* **Multithreading via (also unique to hxt) Workers**
* **User notifications**
* **Microseconds and long microseconds**
* **Toolbars**
* **Fields have a cancel/clear button**
* **Clicking on an error message in the script editor copies the message to the clipboard**
* ***Matches** operator
```
   "foobar" matches wildcard pattern "b" #true
   "Foobar" matches regex pattern "^f.*r$" #false
```
* **IFF**
* **git and diff friendly project structure or binary stacks**
* sqldate

* If you remember HyperCard, you might have some old HyperCard stacks. If you have some old HyperCard stacks, you probably want to be able to use them. With hxt, you can.
* If you use OpenXTalk, or LiveCode, you can open those stacks, too.

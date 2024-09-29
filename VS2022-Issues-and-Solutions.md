### Distracting White Outline Box on Current Line

![Untitled](https://github.com/user-attachments/assets/beaef109-5964-4d75-bcdf-6af1f1265609)

#### Solution
Go to `Tools > Options > Text Editor > General > Display > Highlight Current Line` and uncheck the box

---

### Method Colors Flash White and Blue while Scrolling

#### Solution
Close VS2022 and delete the `.vs` folder. Problem seems to gradually go away on its own.

---

### `Backspace` Key and Other Keys do not Work

#### Solution
Restart VS2022. May need to restart more than once. No idea what's causing this.

---

### `Ctrl + D` does not duplicate current line onto next line

#### Solution
Go to `Tools > Options > Environment > Keyboard`. In the `Show commands containing` text box, type `Edit.Duplicate`. Select the `Edit.Duplicate` command from the list. In the Press shortcut keys text box, press `Ctrl + D`. Click `Assign` to assign the shortcut. Click `OK` to save the changes.
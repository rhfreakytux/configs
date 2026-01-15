# ⌨️ Vim Shortcuts Cheat Sheet

A quick reference guide for essential Vim operations including block editing, visual selection, and search navigation.

---

## 🛠 Multi-Line Editing

### To Comment Out Lines
1. **Enter Visual Block Mode:** Press `Ctrl + v` and use arrow keys (or `j`/`k`) to select the lines.
2. **Enter Insert Mode:** Press `Shift + i`.
3. **Insert Character:** Type your comment character (e.g., `#` or `//`).
4. **Apply to All:** Press `Esc`.

### To Uncomment Lines
1. **Enter Visual Block Mode:** Press `Ctrl + v`.
2. **Select:** Highlight the comment characters you want to remove.
3. **Delete:** Press `x`.

---

## 👁 Visual Selection Modes

| Shortcut | Mode | Description |
| :--- | :--- | :--- |
| `v` | **Visual** | Selects text character by character. |
| `Shift + v` | **Visual Line** | Selects the entire line. |
| `Ctrl + v` | **Visual Block** | Selects a rectangular column or block. |

---

## 🔍 Search Navigation

After searching for a term using `/keyword`:

* **`n`** : Jump to the **next** match (Forward).
* **`N`** : Jump to the **previous** match (Backward).

---

## 💾 Saving and Exiting

| Command | Action |
| :--- | :--- |
| **`:x`** | **Save and Exit** (Only writes if changes were made; preserves timestamp). |
| **`:wq`** | **Save and Exit** (Writes changes and always updates timestamp). |
| **`:q!`** | **Force Quit** (Exit without saving changes). |
| **`u`** | **Undo** last change. |
| **`Ctrl + r`** | **Redo** undone change. |

---

*Created for quick reference during system administration and dev tasks.*

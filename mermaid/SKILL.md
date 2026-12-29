---
name: mermaid
description: Draw a diagram in the terminal. Write it as mermaid, render it to text with mermaid-ascii, and print it in the reply. Use when the user asks for a diagram, graph, flow, mermaid, or "show me how X connects", and when explaining a call graph, request flow, state machine or the shape of a diff is clearer drawn than written.
---

# Mermaid in the terminal

The user reads replies in a terminal, and nvim shows the same diagrams with `:ReviewDiagram`
(tuicr-review.nvim). Mermaid source is not rendered anywhere on its own, so draw it as text.

## Steps

1. **Decide what the picture must show.** Draw only the nodes and edges the point depends on,
   at most about 12 nodes. Label the edges ("calls", "writes", "on error"). If one sentence
   would say it, write the sentence and skip the diagram.
2. **Write the mermaid** using only what mermaid-ascii draws:
   - `graph TD` (layers) or `graph LR` (flows), and `sequenceDiagram`.
   - Labels as `id["text"]`, with short plain ids (`n1`, `parse`). Write `'` instead of `"`
     inside a label.
   - `a -->|label| b` for edges, `a --> b & c` to fan out, and `subgraph name ... end`.
   - Never put `-->`, `---`, `==>`, `:::` or `%%` inside an id. No `class` lines, no
     `classDef`. Nothing that isn't a flowchart or a sequence diagram.
3. **Save and render it:**
   ```bash
   mkdir -p ~/.cache/claude-diagrams
   cat > ~/.cache/claude-diagrams/<short-name>.mmd <<'EOF'
   graph TD
       ...
   EOF
   mermaid-ascii -f ~/.cache/claude-diagrams/<short-name>.mmd
   ```
   If it fails, fix the syntax once from the error. If `mermaid-ascii` is not installed, say so
   and give the install line:
   `gh release download -R AlexanderGrooff/mermaid-ascii -p 'mermaid-ascii_Linux_x86_64.tar.gz' -O - | tar xz -C ~/.local/bin mermaid-ascii`
4. **Put it in the reply.** The user does not reliably see Bash output, so copy the rendered
   text into a ` ```text ` block in your message. Below it, give the ` ```mermaid ` source and
   the `.mmd` path. In nvim, `:ReviewDiagram <path>` draws it, and so does the cursor on that
   block in any buffer.
5. **One line under the drawing** saying what it shows. Don't repeat the diagram in prose.

## Reviewing a change as a graph

For "show this diff / MR as a graph":
- Nodes are the changed functions, labelled `name file:line`. Use one "(top level)" node per
  file for changes outside any function.
- Edges are calls between changed functions only (`-->|calls|`).
- Number the nodes in review order, callees first, so each function is read after what it
  calls.

Find the calls with LSP (`callHierarchy`) or by reading the code. In nvim, `;g` in a
`:Review` builds the same graph from the real LSP and reorders the file panel to match.

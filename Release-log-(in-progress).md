# For v0.1.4

## Diagram Renderer
- Added support for drawing UML diagrams through textual representation #22
- Draw sequence diagrams using JS-Sequence-Diagrams
- Draw flowcharts using flowchart.js
- Draw diagrams using graphviz
- Draw diagrams using mermaid (mermaid can draw Gant diagrams)

## Database
### Removed:
- accidentally added debug statement
- '.md' for file name

### Fix:
- resolve folder Path
- done() to follow asynchronous test
- loading of file that replace '\\"' to '"'

### New Function:
- copyFile (fileId) to current folder
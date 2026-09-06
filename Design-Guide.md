<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Simple Lean Six Sigma — Basic Design Guide</h1><h2>1. Design Philosophy</h2><p><strong>Simple Lean Six Sigma</strong> is a collection of practical Lean Six Sigma tools available directly in the browser.</p><p>The visual design should reinforce the core promise of the application:</p><blockquote><p><strong>Focus on the work, not on the template.</strong></p></blockquote><p>Users should be able to open a tool, understand it immediately, enter their information, and export the result without worrying about formatting, Office compatibility, or maintaining a template.</p><h3>Design principles</h3><p>The interface should be:</p><ul><li><p><strong>Simple</strong> — Avoid unnecessary UI, decoration, and configuration.</p></li><li><p><strong>Clear</strong> — Information hierarchy should be obvious at a glance.</p></li><li><p><strong>Practical</strong> — Every visual element should support the user's work.</p></li><li><p><strong>Structured</strong> — Lean Six Sigma is about structure, so the interface should feel organized and intentional.</p></li><li><p><strong>Neutral</strong> — The application should provide a professional canvas for many different types of work.</p></li><li><p><strong>Approachable</strong> — Users should not need to be Lean Six Sigma experts to understand how to use a tool.</p></li><li><p><strong>Consistent</strong> — All tools should feel like parts of the same application.</p></li><li><p><strong>Quiet</strong> — The interface should never compete with the content users are creating.</p></li></ul><p>The overall aesthetic should be closer to a <strong>modern productivity/workbench application</strong> than to traditional enterprise software.</p><hr><h1>2. Visual Personality</h1><p>The visual personality of Simple Lean Six Sigma should communicate:</p>
Attribute | Desired feeling
-- | --
Simple | "I know what to do."
Professional | "I can use this at work."
Modern | "This feels like a current web application."
Practical | "This tool helps me get something done."
Reliable | "My work is safe and predictable."
Lightweight | "I can just open it and start."
Structured | "Everything has its place."

<p>Avoid extremely large headings.</p><p>Simple Lean Six Sigma is a tool, not a marketing landing page.</p><hr><h1>5. Spacing</h1><p>Use a consistent spacing system based on multiples of 4px.</p><p>Recommended values:</p><pre><code class="language-text">4px
8px
12px
16px
20px
24px
32px
40px
48px
64px
</code></pre><p>Prefer consistent spacing over individually tuned margins.</p><p>For example:</p><ul><li><p><strong>8px</strong> — spacing within compact controls</p></li><li><p><strong>16px</strong> — standard component spacing</p></li><li><p><strong>24px</strong> — spacing between related sections</p></li><li><p><strong>32px</strong> — major section separation</p></li><li><p><strong>48px+</strong> — page-level separation</p></li></ul><p>The interface should have enough whitespace to make the structure obvious.</p><hr><h1>6. Layout</h1><p>The application should use a predictable application layout.</p><p>A typical tool page should follow this structure:</p><pre><code class="language-text">┌─────────────────────────────────────────────────────────────┐
│ Header                                                      │
├──────────────┬──────────────────────────────────────────────┤
│              │                                              │
│ Navigation   │ Tool Header                                  │
│              │                                              │
│              │ ┌──────────────────────────────────────────┐ │
│              │ │                                          │ │
│              │ │             Tool Workspace              │ │
│              │ │                                          │ │
│              │ └──────────────────────────────────────────┘ │
│              │                                              │
│              │ Actions / Export                             │
│              │                                              │
└──────────────┴──────────────────────────────────────────────┘
</code></pre><p>The exact layout can evolve, but users should always understand:</p><ol><li><p><strong>Where they are</strong></p></li><li><p><strong>What tool they are using</strong></p></li><li><p><strong>Where the workspace is</strong></p></li><li><p><strong>How to edit the content</strong></p></li><li><p><strong>How to save/export their work</strong></p></li></ol><hr><h1>7. Navigation</h1><p>Navigation should be lightweight.</p><p>Tools should be grouped by purpose rather than simply presented as a long alphabetical list.</p><p>Possible categories:</p><pre><code class="language-text">Define
  SIPOC
  VOC / CTQ

Measure
  Process Map
  Data Collection Plan
  Histogram

Analyze
  Fishbone Diagram
  Pareto Chart
  Scatter Plot

Improve
  ...

Control
  ...

Other
  ...
</code></pre><p>The categories should not become a rigid representation of DMAIC if a tool does not naturally belong there.</p><p>The goal is <strong>discoverability</strong>, not methodology enforcement.</p><hr><h1>8. Tool Pages</h1><p>Every tool should follow a consistent visual pattern.</p><h2>Tool Header</h2><p>Each tool should have:</p><pre><code class="language-text">Tool Name
Short description

[Save] [Export] [More]
</code></pre><p>Example:</p><pre><code class="language-text">SIPOC

Map the high-level suppliers, inputs, process, outputs,
and customers of a process.

                         [Save] [Export]
</code></pre><p>The description should explain the tool in plain language.</p><p>Avoid descriptions that assume expert knowledge.</p><hr><h1>9. The Workspace Is the Product</h1><p>The most important area of every tool is the workspace.</p><p>The workspace should receive the majority of the visual attention.</p><p>UI elements surrounding the workspace should remain visually quiet.</p><p>For example:</p><pre><code class="language-text">┌──────────────────────────────────────────────────────┐
│                                                      │
│                    TOOL WORKSPACE                    │
│                                                      │
│                                                      │
└──────────────────────────────────────────────────────┘
</code></pre><p>Avoid excessive:</p><ul><li><p>Cards inside cards</p></li><li><p>Borders inside borders</p></li><li><p>Shadows</p></li><li><p>Gradients</p></li><li><p>Decorative illustrations</p></li><li><p>Large empty headers</p></li></ul><p>The user's Lean Six Sigma artifact should be the visual center of the application.</p><hr><h1>10. Forms and Input Fields</h1><p>Inputs should be simple and predictable.</p><p>Recommended appearance:</p><pre><code class="language-text">Label

┌───────────────────────────────────────────────┐
│ Enter value...                                │
└───────────────────────────────────────────────┘
</code></pre><p>Use:</p><ul><li><p>White backgrounds</p></li><li><p>Subtle borders</p></li><li><p>Moderate corner radius</p></li><li><p>Clear focus states</p></li><li><p>Comfortable input height</p></li></ul><p>Avoid overly rounded "pill" inputs.</p><p>A moderate radius such as:</p><pre><code class="language-text">4px–8px
</code></pre><p>is recommended.</p><hr><h1>11. Buttons</h1><p>Buttons should have clear hierarchy.</p><h3>Primary</h3><p>Used for the most important action.</p><pre><code class="language-text">┌────────────────┐
│ Save Changes   │
└────────────────┘
</code></pre><h3>Secondary</h3><p>Used for common but less important actions.</p><pre><code class="language-text">┌────────────────┐
│ Export         │
└────────────────┘
</code></pre><h3>Tertiary / Ghost</h3><p>Used for lightweight actions.</p><pre><code class="language-text">Cancel
</code></pre><h3>Destructive</h3><p>Used for actions such as deleting data.</p><pre><code class="language-text">Delete
</code></pre><p>Do not make every button visually prominent.</p><p>If everything screams, nothing is shouting useful information.</p><hr><h1>12. Icons</h1><p>Use icons primarily to reinforce actions that users already understand.</p><p>Recommended icon style:</p><ul><li><p>Simple</p></li><li><p>Outline-based</p></li><li><p>Consistent stroke width</p></li><li><p>Minimal detail</p></li></ul><p>Examples:</p><pre><code class="language-text">Save       ↓
Download   ↓
Export     ↓
Delete     ↓
Add        +
Settings   ⚙
</code></pre><p>Icons should generally be accompanied by text when the action may not be immediately obvious.</p><p>Avoid icon-only controls unless the icon is widely understood or the UI provides a tooltip.</p><hr><h1>13. Cards</h1><p>Cards should be used sparingly.</p><p>Cards are appropriate for:</p><ul><li><p>Tool selection</p></li><li><p>Tool metadata</p></li><li><p>Settings</p></li><li><p>Secondary information</p></li><li><p>Empty states</p></li></ul><p>Cards should <strong>not</strong> be used automatically around every section.</p><p>A page consisting of:</p><pre><code class="language-text">┌──────────┐
│ Card     │
│ ┌──────┐ │
│ │ Card │ │
│ └──────┘ │
└──────────┘
</code></pre><p>should generally be avoided.</p><p>Prefer open layouts whenever possible.</p><hr><h1>14. Borders and Shadows</h1><p>Borders should do most of the structural work.</p><p>Recommended:</p><pre><code class="language-text">border: 1px solid #E2E8F0;
</code></pre><p>Shadows should be subtle and reserved for elements that genuinely need elevation:</p><ul><li><p>Dropdowns</p></li><li><p>Dialogs</p></li><li><p>Popovers</p></li><li><p>Floating menus</p></li></ul><p>Avoid strong shadows around normal content.</p><p>The application should feel <strong>flat, clean, and organized</strong>.</p><hr><h1>15. Tool-Specific Visual Language</h1><p>Different Lean Six Sigma tools naturally have different visual structures.</p><p>The application should allow each tool to have its own workspace while maintaining the same surrounding UI.</p><p>For example:</p><h3>SIPOC</h3><p>A structured five-column workspace:</p><pre><code class="language-text">Supplier | Input | Process | Output | Customer
</code></pre><h3>Fishbone Diagram</h3><p>A visual diagram where relationships and hierarchy are more important than conventional form layout.</p><h3>Pareto Chart</h3><p>A chart-focused workspace.</p><h3>Process Map</h3><p>A flow-oriented canvas.</p><p>The <strong>application chrome stays consistent</strong>, while the <strong>workspace adapts to the tool</strong>.</p><p>This distinction is important.</p><blockquote><p><strong>Simple Lean Six Sigma should feel like one application containing many specialized workbenches.</strong></p></blockquote><hr><h1>16. Canvas-Based Tools</h1><p>Tools involving diagrams should use a canvas-oriented design.</p><p>The canvas should feel like a clean sheet of paper.</p><p>Recommended characteristics:</p><ul><li><p>Neutral background</p></li><li><p>Clear working area</p></li><li><p>Minimal UI chrome</p></li><li><p>Visible selection states</p></li><li><p>Simple connectors</p></li><li><p>Consistent shapes</p></li><li><p>Predictable alignment and spacing</p></li></ul><p>Controls such as zoom, undo, redo, and layout should remain accessible but unobtrusive.</p><p>Example:</p><pre><code class="language-text">┌─────────────────────────────────────────────────────┐
│  ← Undo   → Redo                         − 100% +   │
│                                                     │
│                                                     │
│                  CANVAS                             │
│                                                     │
│                                                     │
└─────────────────────────────────────────────────────┘
</code></pre><hr><h1>17. Export-Oriented Design</h1><p>Export is an important part of the product.</p><p>Users should be able to create an artifact in the application and then take it elsewhere.</p><p>Exports should preserve:</p><ul><li><p>Layout</p></li><li><p>Typography</p></li><li><p>Colors</p></li><li><p>Relationships</p></li><li><p>Alignment</p></li><li><p>Readability</p></li></ul><p>The application should visually distinguish between:</p><p><strong>Editing UI</strong></p><p>and</p><p><strong>The actual artifact</strong></p><p>The export should contain the artifact, not the application interface around it.</p><p>For example, exporting a SIPOC should produce the SIPOC itself, not the navigation bar, tool controls, or browser-style UI.</p><hr><h1>18. Save / Load Experience</h1><p>Because files are stored locally as XML, the interface should make the concept understandable without exposing unnecessary technical details.</p><p>Prefer:</p><pre><code class="language-text">Save
Open
Save As
Export
</code></pre><p>rather than exposing:</p><pre><code class="language-text">XML Serialization
Import XML
Deserialize
</code></pre><p>The XML format is an implementation detail.</p><p>The user experience should communicate:</p><blockquote><p><strong>Your work is yours, and you can save it locally and open it again later.</strong></p></blockquote><hr><h1>19. Empty States</h1><p>Empty states should be helpful rather than decorative.</p><p>Example:</p><pre><code class="language-text">No items yet

Start building your SIPOC by adding a supplier,
input, process, output, or customer.

[Add Item]
</code></pre><p>Avoid giant illustrations or excessive messaging.</p><p>The empty state should answer:</p><ol><li><p>What is missing?</p></li><li><p>What should I do?</p></li><li><p>How do I start?</p></li></ol><hr><h1>20. Notifications and Feedback</h1><p>Actions should provide clear but unobtrusive feedback.</p><p>Examples:</p><pre><code class="language-text">✓ File saved

✓ Export completed

! Could not open file

× Item deleted
</code></pre><p>Use toast notifications for short-lived feedback.</p><p>Do not interrupt the user's workflow with unnecessary dialogs.</p><p>For destructive or irreversible actions, confirmation dialogs are appropriate.</p><hr><h1>21. Responsive Design</h1><p>The application should work on:</p><ul><li><p>Desktop</p></li><li><p>Laptop</p></li><li><p>Tablet</p></li><li><p>Smaller screens where practical</p></li></ul><p>However, not every Lean Six Sigma canvas needs to become a perfect mobile experience.</p><p>For complex diagramming tools, it is acceptable to prioritize larger screens while maintaining reasonable usability on smaller devices.</p><p>Responsive behavior should preserve the workspace rather than simply shrinking everything.</p><hr><h1>22. Accessibility</h1><p>Accessibility should be treated as part of the design system.</p><p>Minimum expectations:</p><ul><li><p>Keyboard navigation</p></li><li><p>Visible focus states</p></li><li><p>Sufficient color contrast</p></li><li><p>Labels for form controls</p></li><li><p>Meaningful button text</p></li><li><p>Tooltips for unfamiliar icons</p></li><li><p>Do not rely on color alone to communicate meaning</p></li><li><p>Appropriate semantic HTML</p></li><li><p>Accessible dialogs and menus</p></li></ul><p>A user should be able to understand the application without having perfect color perception or using a mouse.</p><hr><h1>23. Dark Mode</h1><p>Dark mode can be supported, but it should not be allowed to complicate the core design system.</p><p>The same principles apply:</p><ul><li><p>Neutral backgrounds</p></li><li><p>Clear surfaces</p></li><li><p>Subtle borders</p></li><li><p>High readability</p></li><li><p>Restrained accent colors</p></li></ul><p>Avoid simply inverting the light theme.</p><p>Canvas-based tools may require special consideration because exported artifacts should generally remain optimized for printing and sharing.</p><hr><h1>24. Design Tokens</h1><p>Where possible, visual values should be centralized as design tokens.</p><p>Example:</p><pre><code class="language-css">:root {
  --color-primary: #2563EB;
  --color-primary-hover: #1D4ED8;
  --color-primary-light: #EFF6FF;

  --color-background: #F8FAFC;
  --color-surface: #FFFFFF;

  --color-border: #E2E8F0;
  --color-border-strong: #CBD5E1;

  --color-text-primary: #0F172A;
  --color-text-secondary: #475569;
  --color-text-muted: #64748B;

  --color-success: #16A34A;
  --color-warning: #D97706;
  --color-error: #DC2626;
  --color-info: #0284C7;

  --radius-sm: 4px;
  --radius-md: 6px;
  --radius-lg: 8px;

  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;
}
</code></pre><p>The exact values can change as the application evolves. Consistency is more important than the specific numbers.</p><hr><h1>25. Design Rules of Thumb</h1><p>When designing a new component or tool, ask:</p><h3>1. Does this help the user work?</h3><p>If not, remove it.</p><h3>2. Does it look like it belongs to Simple Lean Six Sigma?</h3><p>If not, bring it back toward the common design language.</p><h3>3. Is the workspace still the most important thing?</h3><p>If not, reduce the surrounding UI.</p><h3>4. Can the user understand what to do without instructions?</h3><p>If not, improve the hierarchy or labeling.</p><h3>5. Are colors communicating something meaningful?</h3><p>If not, consider removing them.</p><h3>6. Can this component be reused by another tool?</h3><p>If yes, make it part of the shared design system.</p><hr><h1>26. The Golden Rule</h1><p>The most important design rule for Simple Lean Six Sigma is:</p><blockquote><p><strong>The application should disappear while the user is working.</strong></p></blockquote><p>The user should not be thinking about the web app.</p><p>They should be thinking about their process, their data, their problem, and their improvement.</p><p>The interface is the workbench.</p><p><strong>The work is the product.</strong></p></body></html><!--EndFragment-->
</body>
</html>
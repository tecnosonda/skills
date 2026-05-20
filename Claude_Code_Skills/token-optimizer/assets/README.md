# Token Optimizer Assets

Visual and interactive assets for the Token Optimizer skill.

## Dashboard Files

### dashboard.html
Main interactive analytics dashboard showing:
- Per-turn token distribution (stacked area chart)
- Cost estimates across pricing tiers (line chart)
- Quick wins section (high ROI optimizations)
- Medium-priority recommendations
- Advanced/structural recommendations
- Category browsing (color-coded)
- Session metrics and trends

Opens in browser (no server required).

### fleet-demo.html
Multi-session fleet monitoring demonstration:
- Shows how multiple sessions report to daemon
- Displays aggregate metrics across fleet
- Highlights cost patterns and anomalies
- Shows quality trends (7, 30, 90-day windows)
- Example use case for organizations

## Visual Assets

### logo.svg
Token Optimizer brand logo (vector format)

### logo.txt
Text-based logo variant for CLI output

### hero-terminal.svg
Terminal-style visual for documentation hero section

### how-it-works.svg
Visual flowchart showing 5-phase workflow:
1. Initialize
2. Quick Audit (parallel agents)
3. Analysis (synthesis)
4. Present Findings (dashboard)
5. Implementation & Verification

### before-after.svg
Visual comparison showing context recovery:
- Before optimization (bloated overhead)
- After optimization (streamlined setup)
- Token savings visualization

### quality-example.svg
Example quality score visualization showing:
- 7-signal breakdown
- Quality trends over time
- Impact of compaction events

### status-bar.svg
Status bar visualization for CLI output

### user-profiles.svg
User profile icons (for demo/documentation)

## Documentation Images

### dashboard-overview.png
Screenshot of main dashboard showing full layout and features

## Asset Usage

These assets are used in:
- **dashboard.html** - Embedded SVG graphics and interactive charts
- **fleet-demo.html** - Fleet monitoring visualization
- **README.md** - Documentation and tutorials
- **GitHub** - Repository landing page
- **Marketing** - Blog posts and announcements

## Integration

Assets are referenced via:
- Local file paths (in HTML files)
- Data URIs (embedded in generated HTML)
- CDN links (if deployed)

For offline use, SVG and image files can be embedded directly in generated dashboards.

## Customization

All SVG assets are editable vector graphics:
1. Open in Inkscape, Adobe Illustrator, or any SVG editor
2. Modify colors, text, or layout
3. Export as SVG or PNG
4. Update references in HTML

Color scheme uses:
- Primary: #2563eb (Tailwind blue-600)
- Success: #10b981 (Tailwind green-600)
- Warning: #f59e0b (Tailwind amber-500)
- Error: #ef4444 (Tailwind red-500)

## Source Files

Full SVG and image sources available at:
https://github.com/alexgreensh/token-optimizer/tree/main/skills/token-optimizer/assets

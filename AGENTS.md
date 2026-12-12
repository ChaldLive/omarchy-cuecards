# AGENTS.md

## Project: omarchy-cuecards

### Vision

A personal cognitive dashboard rather than another task manager.

Omarchy Cue Cards provides an unobtrusive, readily accessible collection of thoughts, ideas, principles and reminders that the user wishes to keep within their field of attention.

**Nothing elaborate — just something genuinely useful.**

### Development philosophy

Experimentation drives iteration; iteration drives evolution.

- Favour simplicity over premature abstraction.
- Let architectural decisions emerge from actual requirements.
- Prefer small, working increments over comprehensive upfront implementations.
- Treat experimentation as an integral part of development.
- Challenge assumptions and discuss architectural alternatives openly.
- Avoid introducing functionality without an identifiable purpose.

### Technical direction

- Native integration with the Omarchy desktop environment.
- Quickshell and QML as the primary presentation technologies.
- Hyprland integration where appropriate.
- Markdown as the initial persistence format.
- Neovim as an external editing environment.
- Rust may be introduced when justified by actual requirements.

### Architectural principles

- Maintain a clear separation between presentation, application logic and persistence.
- Prefer native Omarchy mechanisms over custom infrastructure.
- Avoid modifying upstream Omarchy source files.
- Respect the active Omarchy theme.
- Prioritise keyboard-driven interaction.
- Minimise external dependencies.
- Keep the system local and independent of cloud services.

### Upstream integrity

- Never modify upstream Omarchy installation files.
- Keep the plugin independently installable and removable.
- Use supported extension and configuration mechanisms.
- If the upstream architecture prevents an intended
  implementation, stop and discuss alternatives before
  proceeding.

### Initial scope

The first working implementation should provide:

- A native Omarchy bar widget.
- A toggleable cue card panel.
- Rendering of a single cue card.

Subsequent iterations may introduce:

- Markdown-based card discovery and loading.
- Keyboard navigation.
- Categories and prioritisation.
- Automatic refreshing.
- External editing through Neovim.

These are prospective features, not commitments.

### AI collaboration

The human developer and AI agent collaborate as architectural peers.

- Discuss significant architectural decisions before implementation.
- Present alternatives and their trade-offs.
- Do not silently introduce dependencies or architectural changes.
- Distinguish verified facts from assumptions.
- Verify integration mechanisms against the installed Omarchy version.
- Preserve the developer's ability to understand and maintain the entire codebase.
- Keep documentation aligned with the evolving implementation.

### Development workflow

1. Explore.
2. Discuss.
3. Experiment.
4. Implement.
5. Evaluate.
6. Refine.

Repeat as necessary.

### Current milestone

Investigate the native Omarchy plugin architecture and establish the smallest possible working plugin capable of displaying a single cue card.

The initial objective is to understand the integration mechanism, not to deliver a complete application.


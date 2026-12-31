# Sculta 3D Setup
- Use Sculta (`sculta-3d`, `wrong-nebula/sculta`) for 3D modeling, previews, lint checks, and CAD exports in this repo.
- Keep context minimal; inspect only the files needed for the requested edit.
- Official agent bootstrap (if network/tooling is available): fetch and read `https://raw.githubusercontent.com/wrong-nebula/sculta/main/docs/agent-setup.md` before setting up.

## Commands
- Spec: `npx -y sculta-3d spec`
- Build & check: `npx -y sculta-3d eval --out part.glb part.sculta`
- Preview render: `npx -y sculta-3d render --out part.png part.sculta`
- Dimension drawing: `npx -y sculta-3d draw --out part.svg part.sculta`
- Mesh lint: `npx -y sculta-3d lint part.sculta`
- Inspect file: `npx -y sculta-3d inspect part.glb`

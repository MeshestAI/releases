# Meshest Releases

## File placement and ownership

- Before adding a file, identify the owning module. Extend it when it already owns the behavior. Create a file only when you can name its distinct responsibility, lifecycle, or testable interface, explain why it needs a separate boundary, and identify what will use it.
- Keep the standalone bootstrap and its public verification record at their documented paths. Place new release material with the bootstrap or manifest family that consumes it.
- Keep each provider's launcher, worker, and manifest together. Keep feature-local styles, focused tests, and fixtures with their owning feature or test family. Exclude tests and standalone test fixtures from shipped payloads. Include runtime fixtures when the shipped feature uses them. Choose specific names such as `persistence`, `usage`, or `review` and avoid catch-alls such as `misc`, `utils`, and `common`.
- Add a subfolder when a coherent family obscures other responsibilities. Keep cohesive modules together and base splits on ownership and behavior. Reserve root-level files for entry points and repository-wide responsibilities.
- Depend on another area's focused interface. Keep imports acyclic, define shared contracts in one place, and keep release and trial tooling out of shipped code's dependency graph.
- Preserve immutable release references and the bootstrap invocation. Keep private artifacts and pilot information in their authorized storage.
- Update imports, runtime lookups, package inputs, test discovery, and current docs in the same change. Preserve public commands, IPC contracts, and saved data formats unless a separate migration is approved. Separate behavior changes from file moves. Compare selected test files before and after, and run the affected entry points, including packaging and published reproduction commands when they depend on a moved file.

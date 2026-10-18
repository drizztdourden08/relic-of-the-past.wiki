<!-- @layer docs @kind doc -->
# Inventory Widget

A live grid of the items Link currently owns. Items show up as you collect them.

- View modes let you pick between different grid sizes and groupings.
- Sprites are pulled straight from your ROM, so they match the game ([Sprite Tools](User-Guide-Sprite-Tools)).
- It's handy for tracking completion and planning routes.

## Data source

The widget polls the live inventory each frame through the tracker bridge (`WasmGetInventoryState` and
`WasmGetGameUIState`); see the [Inventory & Progress hooks](Hooks-State-Queries-Inventory). State
lives in `apps/desktop/src/stores/game-ui-store/game-ui-store.constants.ts`.

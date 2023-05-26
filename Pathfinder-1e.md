  - Perception take-10. A Hidden token will not be seen by a viewing token without a Spot effect unless the Perception take-10 setting is enabled.
  - The Spot and Hidden effects aren't "Buff"-style effects, so the PF1 actor sheet UI doesn't have a way to delete the effects once they've been added by rolling. You could use [DFreds Effects Panel](https://foundryvtt.com/packages/dfreds-effects-panel) or [Visual Active Effects](https://foundryvtt.com/packages/visual-active-effects), or I made these scripts that you can put on the macro bar.

'Remove Hidden' Script Macro:
```
const controlled = canvas.tokens.controlled;
const label = game.i18n.localize('stealthy.hidden.label');
controlled.forEach(token => {
  const actor = token.actor;
  const effects = actor.effects.filter(e => e.label === label).map(e => e.id);
  if (effects.length > 0) {
    actor.deleteEmbeddedDocuments('ActiveEffect', effects);
  }
});
```

'Remove Spot' Script Macro:
```
const controlled = canvas.tokens.controlled;
const label = game.i18n.localize('stealthy.spot.label');
controlled.forEach(token => {
  const actor = token.actor;
  const effects = actor.effects.filter(e => e.label === label).map(e => e.id);
  if (effects.length > 0) {
    actor.deleteEmbeddedDocuments('ActiveEffect', effects);
  }
});
```

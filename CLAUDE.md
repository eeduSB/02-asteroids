# CLAUDE.md

Aquest fitxer dona indicacions a Claude Code (claude.ai/code) per treballar amb el codi d'aquest repositori.

## Projecte

Clon del clàssic arcade Asteroids, fet amb HTML5 Canvas pur i JavaScript ES6+, sense frameworks, sense bundler i sense dependències. Tot el repositori es redueix a tres fitxers: `index.html`, `game.js` i `favicon.svg`.

## Com executar-lo

No hi ha pas de build ni gestor de paquets. Obre `index.html` directament al navegador, o serveix-lo localment:

```bash
npx serve .
```

Després visita `http://localhost:3000`.

No hi ha tests automatitzats, linter ni comandes de build — per verificar canvis, executa el joc al navegador i juga-hi.

## Arquitectura

Tot el codi viu a `game.js` com un bucle de joc clàssic (`requestAnimationFrame`) que crida `update(dt)` / `draw()`, operant sobre estat mutable a nivell de mòdul (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, `state`).

- **Entitats** (`Bullet`, `Asteroid`, `Ship`, `Particle`): cada una és una classe autònoma amb el seu propi `update(dt)` i `draw()`. No hi ha classe base compartida ni sistema d'entitats-components — qualsevol entitat nova hauria de seguir el mateix patró autocontingut.
- **Espai toroidal**: totes les entitats envolten la seva posició amb `wrap(v, max)` respecte als límits del canvas (`W=800`, `H=600`) en lloc de limitar-la o eliminar-la als marges.
- **Màquina d'estats del joc**: `state` és `'playing' | 'dead' | 'gameover'`, bifurcat al principi d'`update(dt)`. `'dead'` és un retard temporitzat de reaparició (`deadTimer`); `'gameover'` espera la tecla Espai per cridar `initGame()`.
- **Divisió d'asteroides**: la mida és un enter 3→2→1 (els arrays `RADII`/`SPEEDS`/`POINTS` s'indexen per mida); `Asteroid.split()` retorna dos asteroides més petits, i es destrueixen en arribar a mida 1. La detecció de col·lisions (bala-asteroide, nau-asteroide) es fa en línia dins `update(dt)` mitjançant distància circular (`dist`) comparada amb `radius`.
- **Input**: l'estat cru de tecles viu a `keys` (premuda) i `justPressed` (detecció de flanc, consumida amb `pressed(code)`), alimentat pels listeners `keydown`/`keyup` a dalt del fitxer.
- **Progressió de nivell**: en netejar tots els asteroides es crida `nextLevel()`, que incrementa `level` i genera `3 + level` asteroides grans amb `spawnAsteroids(count)` (que garanteix una distància de seguretat respecte al centre on reapareix la nau).

El text visible (HUD, pantalla de game over) és en castellà — mantén coherència amb l'idioma existent si n'afegeixes de nou, llevat que es demani explícitament canviar-lo.

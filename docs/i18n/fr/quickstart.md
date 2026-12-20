# Premiers pas avec CellFence

Traduction communautaire du [guide en anglais](../../../README.md).

CellFence vérifie que le code du dépôt respecte les frontières entre les
composants de votre architecture, appelés « cellules ». Par exemple, la
cellule `reporting` peut être autorisée à utiliser `parser` sans avoir le
droit d’importer ses modules internes. Si elle contourne le point d’entrée
public de `parser`, CellFence peut signaler `CELLFENCE_PRIVATE_IMPORT`
même si la compilation et les tests réussissent.

Il vous faut **Node.js 20 ou une version ultérieure** et npm. CellFence
est en préversion (0.x). Les schémas et les options de la ligne de
commande peuvent encore changer d’une version mineure à l’autre.

## Essai en une minute

Dans un répertoire vide, exécutez ces commandes avec Bash :

```bash
npm install --save-dev cellfence
npx cellfence init
mkdir -p src/example
echo 'export const example = 1;' > src/example/public.ts
npx cellfence check
```

Résultat attendu :

```text
CellFence check passed.
```

La commande `init` crée un manifeste nommé `cellfence.manifest.json`.
La cellule `example` y est responsable des fichiers sous `src/example/**`.
La commande `echo` crée son point d’entrée public.

## Dans un dépôt existant

À la racine d’un dépôt qui contient déjà du code, préparez un premier
manifeste local :

```bash
npm install --save-dev cellfence
npx cellfence init --no-scaffold
```

Si CellFence ne parvient pas à déduire la structure du dépôt,
`--no-scaffold` arrête l’initialisation au lieu de créer des fichiers
d’exemple. Si un manifeste est produit, relisez-le avant de l’ajouter
à Git. Vérifiez notamment les chemins attribués à chaque cellule, les
points d’entrée publics et les dépendances autorisées. La structure
déduite peut différer de l’architecture souhaitée.

Lancez ensuite la première vérification :

```bash
npx cellfence check --format markdown
```

## Limites et suite

CellFence examine l’état du dépôt. Il ne fournit pas de bac à sable
à l’exécution et ne garantit pas que l’application fonctionne correctement.
Consultez les [limites de l’analyse](../../limitations.md) et le
[guide d’intégration continue](../../ci.md) en anglais avant de choisir
les contrôles à appliquer aux demandes de fusion.

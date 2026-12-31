# Instant

Modifiez la date et l’heure de prise de vue de vos photos et vidéos sur **macOS et Windows**. Instant travaille sur votre ordinateur, sans compte ni envoi de médias.

## Télécharger Instant 1.2

| Système | Téléchargement | Démarrage |
| --- | --- | --- |
| macOS 14 ou ultérieur · Apple Silicon et Intel | [Instant pour Mac](https://github.com/Melc554/Instant/releases/download/v1.2.0/Instant-macOS-universal.zip) | Décompressez l’archive, puis placez Instant dans Applications. |
| Windows 10 et 11 · 64 bits x64 · .NET Framework 4.8 | [Instant pour Windows](https://github.com/Melc554/Instant/releases/download/v1.2.0/Instant-Windows-x64.exe) | Ouvrez l’exécutable portable. |

[Versions et empreintes SHA-256](https://github.com/Melc554/Instant/releases)

La version Mac possède une signature locale et n’est pas notariée par Apple. L’exécutable Windows ne possède pas de certificat d’éditeur. Le système peut afficher un avertissement ou bloquer l’ouverture.

## Corriger une date

1. Glissez vos fichiers dans la fenêtre. La date actuelle et la date proposée apparaissent dans la liste des fichiers.
2. Réglez la date et l’heure dans le fuseau horaire de votre ordinateur. Pour une série, choisissez une référence et activez **Conserver les intervalles** pour décaler chaque fichier de la même durée. Si une date manque, vous pouvez appliquer une date commune.
3. Laissez la synchronisation activée pour que les dates de création et de modification du Finder ou de l’Explorateur correspondent à la prise de vue.
4. Enregistrez les copies dans le dossier de votre choix. L’onglet **Historique** permet de les retrouver pendant la session.

**Modifier les originaux** remplace les fichiers sélectionnés après confirmation, sans sauvegarde permanente. Cette action est irréversible. Testez d’abord sur des copies. Les fichiers sont traités un par un et un arrêt ne rétablit pas les modifications déjà effectuées.

## Formats

- Photos — JPEG, HEIC, HEIF, PNG, TIFF, WebP, AVIF et DNG, dont les fichiers ProRAW compatibles.
- Vidéos — MOV, MP4 et M4V.

Pour Apple Photos, exportez les originaux au préalable. Pour les Live Photos, ajoutez l’image et le MOV. Les fichiers sont traités séparément et leur réassociation dans Photos n’est pas garantie. Les variantes propriétaires et les volumes qui ne permettent pas de régler les dates ou de remplacer un fichier peuvent limiter certaines opérations.

## Composants

Instant utilise [ExifTool](https://exiftool.org/) de Phil Harvey. La version Mac utilise Perl du système et la version Windows embarque le moteur [exiftool-vendored.exe](https://github.com/photostructure/exiftool-vendored.exe), avec Strawberry Perl. Les notices des composants sont incluses dans les distributions.

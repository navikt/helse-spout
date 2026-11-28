# Spout

Lar oss sende meldinger på rapiden for hånd, bak innlogging og med sporing av hvem som sendte hva og hvorfor.

## Hva appen gjør

Spout er en nettside der du limer inn en JSON-melding, skriver en begrunnelse og sender meldingen ut på rapiden. Du kan sende én melding eller flere samtidig.

Bare medlemmer av en bestemt Azure AD-gruppe får logge inn. Spout legger avsender og begrunnelse på meldingen, og skriver hver sending til sikkerloggen. Gjelder meldingen en person, skriver Spout også til auditloggen.

Meldingen kan inneholde maler som Spout fyller ut før sending, for eksempel `{{uuidgen}}`, `{{now}}`, `{{today-1d}}` og `{{NAVIdent}}`.

Kvitteringen viser meldingen slik den ble sendt, og har lenker til loggene.

## Adresser

- Produksjon: https://spout.intern.nav.no
- Dev: https://spout.intern.dev.nav.no

## Integrasjoner

- **Mottar** meldinger fra innloggede brukere via nettsiden.
- **Svarer** på kall fra Speil, som sender meldinger gjennom Spout fra utviklerverktøyene sine, for eksempel for å påminne eller forkaste en vedtaksperiode.
- **Sender** meldingene på rapiden.

## Henvendelser
Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub.

### For NAV-ansatte
Interne henvendelser kan sendes via Slack i kanalen #sykepenger-værsågod

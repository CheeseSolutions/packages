# CheeseSolutions packages

Signed **apt** and **dnf** repositories for the [CheeseSolutions](https://github.com/CheeseSolutions) apps, served at
**https://cheesesolutions.github.io/packages/**. Each app's newest stable release, x86_64 and arm64; older versions
are on the app's GitHub Releases page. Packages installed this way are updated by your package manager.

## Debian, Ubuntu
```sh
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://cheesesolutions.github.io/packages/cheesesolutions.asc | sudo gpg --dearmor -o /etc/apt/keyrings/cheesesolutions.gpg
echo "deb [signed-by=/etc/apt/keyrings/cheesesolutions.gpg] https://cheesesolutions.github.io/packages/apt stable main" | sudo tee /etc/apt/sources.list.d/cheesesolutions.list
sudo apt update && sudo apt install cheesegit
```

## Fedora, RHEL
```sh
sudo dnf config-manager addrepo --from-repofile=https://cheesesolutions.github.io/packages/cheesesolutions.repo
sudo dnf install cheesegit
```

## Signing key
`CheeseSolutions Packages`, RSA 4096, fingerprint `CC65 8973 533D 3CE2 1527  2E79 A91F C809 7C2D 265C`, expires
2028-12-10 (extended before then).

## How it works
`.github/workflows/publish.yml` runs every 6 hours: `dotnet cheese packages check` looks for new stable releases,
`dotnet cheese packages build` rebuilds and signs the whole site, GitHub Pages serves it, and every app is then
installed from it in Debian, Ubuntu and Fedora containers. Nothing is committed. Design: CheeseHub
[ADR 0020](https://github.com/CheeseSolutions/CheeseHub/blob/main/docs/adr/0020-apt-dnf-repository.md).

A publish run that fails is retried after 10 and 45 minutes. If it still fails, `publish-watch.yml` opens an issue here, and
the next successful run closes it (CheeseHub ADR 0028).

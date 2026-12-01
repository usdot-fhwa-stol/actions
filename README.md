# STOL GitHub Actions

These actions are commonly used steps in STOL's GitHub workflows.

## add-stol-apt-repository

Add STOL apt repository to `/etc/apt/sources.list.d` using HTTPS.  Installs the bundled STOL public key, `stol-apt-repository.gpg`, into `/usr/share/keyrings` and uses `signed-by` for GPG verification of repository metadata.  See Debian's [apt-secure documentation](https://manpages.debian.org/stable/apt/apt-secure.8.en.html).

Key fingerprint: `C6DC6F0020EB08256FD0ED127F8275AA1F131E1B`.

The public key must be updated in consuming repositories before key expiration or rotation.

See [action.yml](add-stol-apt-repository/action.yml).

## build-cpp-library

Build a typical STOL C++ library using the library's build.sh script.  Can pass in suffix info for Debian package name.

See [action.yml](build-cpp-library/action.yml).

## deb-s3-upload

Publish Debian packages using [deb-s3](https://github.com/deb-s3/deb-s3#readme), signing repository metadata with the supplied GPG private key.  Requires AWS credentials, the signing key fingerprint and the key's passphrase.

The STOL APT repository signing key is RSA 4096, for signing only, and expires on November 30, 2029 (UTC).  The key is passphrase-protected.

See [action.yml](deb-s3-upload/action.yml).

## setup-deb-s3

Setup [deb-s3](https://github.com/deb-s3/deb-s3) and optionally install minimal helpful tools for building Debian/Ubuntu packages.

See [action.yml](setup-deb-s3/action.yml).

## sonar-scanner

Run [SonarScanner](https://sonarcloud.io/).

To use ensure the following steps have been taken:
* The Sonar project has been created under https://sonarcloud.io/organizations/usdot-fhwa-stol/projects.
* The Sonar project has been set to give **Administer Issues** privileges to the **Issue Administrators** group. This allows developers to mark issues as **false postive** or **won't fix** as necessary because the scanner is not perfect.

See [action.yml](sonar-scanner/action.yml).

# STOL Reusable Workflows

There are resuable workflows included in this repository.

## cpp-module-build

Run a C++ build for STOL projects using the [carma-builds](https://github.com/usdot-fhwa-stol/carma-builds) Docker container.  Includes git revision info in the Debian package name for non-tag builds.

The `publish` input defaults to `true`; set `publish: false` for build-only testing without publishing credentials.  Publishing runs when both `build` and `publish` are enabled and requires the `aws-access-key-id`, `aws-secret-access-key`, `gpg-private-key` and `gpg-passphrase` secrets.  The signing fingerprint defaults to the organization variable `APT_REPO_GPG_KEY_FINGERPRINT`; the optional `gpg-key-fingerprint` input overrides it for controlled testing.

GitHub Actions secrets and variable used by callers:

* Secret `APT_REPO_GPG_PRIVATE_KEY` passed as `gpg-private-key`.
* Secret `APT_REPO_GPG_PASSPHRASE` passed as `gpg-passphrase`.
* Variable `APT_REPO_GPG_KEY_FINGERPRINT` used by default unless `gpg-key-fingerprint` is supplied.

See [cpp-module-build.yml](.github/workflows/cpp-module-build.yml).

## git-revision-info

Get the git revision info string for a repository and store it in the output *git-revision-info*.

See [git-revision-info.yml](.github/workflows/git-revision-info.yml).

## sonar-scanner-cpp

Run [Sonar Scan for C++ projects](https://github.com/marketplace/actions/sonarcloud-scan-for-c-and-c) for STOL projects

To use ensure the following steps have been taken:
* The steps above for the sonar-scanner action have been completed.
* The token from the Sonar project has been added to the target repository under Settings -> Secrets and Variables -> Actions as SONAR_TOKEN in the "Repository secrets" section.

See [sonar-scanner-cpp.yml](.github/workflows/sonar-scanner-cpp.yml).

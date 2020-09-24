## Mac

- Install dependencies with homebrew
  ```sh
  brew install php nodejs core-utils make git composer
  ```
- Install the Symfony Command Line Interface (CLI)

  For detailed installation instructions see <https://symfony.com/download>.

  - Quick install:

  ```sh
  wget https://get.symfony.com/cli/installer -O - | bash # This should still work, because bash is still preinstalled
  # Make your shell find the symfony binary, e.g.
  mkdir -p ~/.local/bin && ln -sf ~/.symfony/bin/symfony ~/.local/bin/
  ```
- Install the symfony SSL certificates for Chrome and Firefox browsers

  ```sh
  symfony server:ca:install
  ```

## Ubuntu

- Install dependencies with apt

  ```sh
  sudo apt install make php php-fpm php-xml php-xdebug php-apcu php-sqlite3 php-curl php-gd composer nodejs npm libnss3-tools git
  ```

- Install the Symfony Command Line Interface (CLI)

  For detailed installation instructions see <https://symfony.com/download>.

  - Quick install:

  ```sh
  wget https://get.symfony.com/cli/installer -O - | bash
  # Make your shell find the symfony binary, e.g.
  mkdir -p ~/.local/bin && ln -sf ~/.symfony/bin/symfony ~/.local/bin/
  ```
- Install the symfony SSL certificates for Chrome and Firefox browsers

  ```sh
  symfony server:ca:install
  ```

## Windows

If you are stuck on Windows, it's best to use the Windows Subsystem for Linux (WSL) for PHP and DataWiz development.

- Install WSL as shown on the [Microsoft documentation pages about WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10). Make sure to enable **WSL version 2** and choose **Ubuntu 20.04 LTS** as the Linux distribution
- Once WSL is up and running, start a WSL shell and proceed with the [installation instructions for Ubuntu](#Ubuntu)
- There's one caveat. To browse the secure version of DataWiz in development, you need to import the symfony certificate:

  - First create the symfony certificate

    ```sh
    symfony server:ca:install
    ```

  - Then copy the certificate to a folder your Windows installation has access to. Let's pick your Desktop. Below replace `YOUR_WINDOWS_USERNAME` with your own Windows Username.

    ```sh
    cp /usr/local/share/ca-certificates/Symfony_dev_CA_*.crt /mnt/c/Users/YOUR_WINDOWS_USERNAME/Desktop/
    ```

  - On your Windows desktop you will then find a certificate file called something like `Symfony_dev_CA_123456789012345678901234567890123456789.crt` (on your computer the digits at the end of the filename will vary). Install it for the **current user** and choose the following certification store: **Trusted Root Certification Authorities** store
  - Reopen browsers so they know about the new certificate
  - Firefox users must install the certificate into the browser's certificate keychain
  - Now you can access the DataWiz application securely at <https://localhost:8000>.

### Why using the Windows Subsystem for Linux?

DataWiz as application is heavily dependent on unix tools.
This is based on the background of the maintainers of this current itereation of the project.
Maybe you will be a future maintainer or you wanna contribute in some way and doesn't have the experience with those tools.
In that case, it is likely that you don't run a Linux or MacOS system, but
without tools like `make` or `awk`, you can't run the intended development process.
This would mean additional work for new developer on Windows and can be prevented.
Microsoft has admitted, that the unix toolchain works much better with running real unix and provides a features implementing exactly that.
So to get DataWiz running on a Windows system you need to run it within the Windows Subsystem for Linux.
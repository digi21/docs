# Licenses
<!-- id: stereosat.config.licencias -->
<!-- origen: 95cebaae8dd59b156606f3d17aec65c6724bef8e -->

The "Licenses" section registers this computer with your stereosat.xyz account and shows its licensed
modules. Paid [extensions](../extensiones/README.md) require a license on the computer.
StereoSat does not require a license without paid extensions.

## Register the computer

1. Click "Activate this computer" (or "Activate licenses on this computer" if an authorization is already saved).
2. On the page in your browser, enter the code shown in the section and approve the registration. If the page does not
   open, click "Open the registration page".

The "Cancel the registration" button cancels the wait for registration approval on stereosat.xyz. The authorization is linked to a key on this computer,
protected by the Trusted Platform Module (TPM, a security chip) or, if none is available, by Windows.

## Use the licenses

StereoSat renews the authorization automatically when less than one-third of its validity period remains, and the
computer needs to connect to stereosat.xyz before the date shown in the section.

| Button | Action |
|---|---|
| "Renew authorization to use the software" | Renews now, for example after purchasing a license |
| "My licenses on stereosat.xyz" | Opens your licenses in the browser |

For each module, the "Licensed modules on this computer" list shows the type (purchase, rental, or
demo), how long it can be used ("use permitted before …"), and the latest release date
covered for new versions ("versions released through …, inclusive"). After activating a license,
restart StereoSat to load the extension.

## Messages

| Message | What to do |
|---|---|
| "No authorization to use the software is saved on this computer; register the computer on stereosat.xyz." | Register the computer |
| "The computer must connect to stereosat.xyz to renew its authorization to use the software." | Connect the computer to the Internet and click "Renew authorization to use the software" |
| "The registration was denied on stereosat.xyz." or "The code expired before the registration was approved." | Register the computer again |
| "The authorization to use the software could not be renewed with stereosat.xyz. …" | StereoSat automatically retries renewing the authorization to use the software; click "Renew authorization to use the software" to retry now |
| "Windows could not create or open this computer's key, so the computer cannot use licenses." | Email soporte@digi21.net |

The authorization is saved in `%LOCALAPPDATA%\StereoSat\argos`.

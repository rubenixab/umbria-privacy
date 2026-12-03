# Privacy Policy — Umbria YouTube Automation

**Last updated: December 3, 2026**

## 1. About this application

Umbria YouTube Automation is a personal project operated by the owner of the Umbria Historias YouTube channel. It automates video uploads to the YouTube channel authorized by its owner. It is not a public service and is not offered to third parties.

## 2. Google account data and permissions

The application uses Google OAuth 2.0 and the YouTube Data API to obtain authorization to upload videos to the channel selected by the owner.

The application uses that authorization only for the channel-upload workflow. It does not intentionally access unrelated Google services or use Google user data for advertising.

## 3. Data processed

Depending on an upload, the workflow may process:
- The OAuth authorization credential required to access the authorized YouTube channel.
- Video files and upload metadata, such as title, description, tags, and visibility settings.
- Technical execution information produced by the automated workflow, such as success or error messages.

## 4. Storage and security

The YouTube OAuth credentials used by the automation are stored as GitHub Actions secrets in the private automation repository and are supplied to the workflow when it runs. They should not be placed in source files, public repositories, or workflow logs.

GitHub may process repository and workflow information under its own privacy and security terms. The project owner controls the repository and its secrets.

## 5. Sharing

The project owner does not sell Google user data or use it for targeted advertising. Data is processed by Google/YouTube and GitHub as necessary to provide their services and operate the upload workflow, subject to their own terms and privacy policies.

## 6. Retention and deletion

The OAuth credential remains in GitHub Actions secrets until the project owner replaces or deletes it. Video files and workflow logs may be retained in the project or by GitHub according to the repository and GitHub Actions settings.

The owner can stop future access by revoking the application's access in their Google Account and can delete the stored credential from GitHub Actions secrets.

## 7. Changes to this policy

This policy may be updated if the application's functionality or data practices change. The latest version will be published on this page.

## 8. Contact

For questions about this policy or the application, contact:

ruben.sas.burgos@gmail.com

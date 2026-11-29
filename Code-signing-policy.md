This is a special article that describes how we do deal with the code signing using services or certificates produced or given to sign binaries of TheXTech. The policy depends on platform, and for the most of cases the code signing is not used. So, this article will only include platform targets which are related to binaries are signed using offered certificates.

# Android
All official builds are signed by [Vitaliy Novichkov](https://github.com/Wohlstand)'s personal self-signed certificate including auto-builds except of pull-requests.

Pull-request nor forks must not be signed by the same certificate, and they gets produced as unsigned packages until the fork owner will apply  their owner certificate to sign produced binaries.

This article might be updated in any time to clarify inaccuracies or extend the terms including adding new platform with a code signing.

# Windows
_All Windows releases since the 1.7.4.3 might be code-signed with assistance of the [SignPath](https://signpath.org/) service._

In order to fulfil requirements of the [SignPath](https://signpath.org/) who offers the free code signing for OSS, the next policy for Windows builds is applied:
* All code-signing is performed during manually-triggered auto-builds way via [GitHub Actions](https://github.com/TheXTech/TheXTech/actions/workflows/windows-ci.yml) CI system.
* No pull-requests will be signed at all.
* Automatically-triggered CI workflows will don't sign at all, or they will sign but using a special self-signed certificate for testing to ensure the code signing mechanism itself works.
* Only Windows-CI builds are manually triggered by the project owner [Vitaliy Novichkov](https://github.com/Wohlstand) will be signed using the release certificate with his personal approve at his SignPath's project profile side. Primarily to produce binaries for official beta or stable releases, or hotfixes.

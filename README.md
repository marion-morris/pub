# Second Thought Experiment downloads

Windows installers and Android packages are on the [releases page](https://github.com/marion-morris/pub/releases). There are none yet.

`updates.json` is the list that the apps read when their About page looks for a newer version. It is signed, and an app ignores a list or a download that does not match the signature.

## Troubleshooting

If something is wrong and the game or app opens, use its Help key. It has more steps and a way to report the problem. These two cases are for when you cannot get that far.

### A game or app will not open, or opens blank

1. Check that you are on Windows 10 or 11. Windows 11 includes WebView2.
2. Install the [x64 .NET 10 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).
3. Install the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/).
4. Open it again.

### An install or update did not work

1. Close the game and open it again. It looks for an update when you open About, and updates only when you press Update.
2. If the update stops partway, press Update again. Your saves and settings stay.
3. If it still fails, download the full package from the [releases page](https://github.com/marion-morris/pub/releases) and install it over the old one. Do not uninstall first.

### Still stuck?

[Report a problem](https://github.com/marion-morris/pub/issues/new?template=problem.yml). Reports are public, so leave out file paths, file names, names, emails, and anything from your saves. Describe a screenshot in words, or hide the private parts first.

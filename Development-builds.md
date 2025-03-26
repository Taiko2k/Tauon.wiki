*Note that if you intend to run a development release, make sure to backup your user data beforehand, as there can be breaking changes or serious bugs.*

Every commit to Tauon attempts to build a release for Linux, macOS and Windows. The latest release from `master` branch is available as a Pre-Release in the [Releases](https://github.com/Taiko2k/Tauon/releases) section.


You can locate the Action run responsible for building the release by clicking on the green checkmark next to a specific commit, then on Details:

![image](https://github.com/user-attachments/assets/65d887b9-7574-4c8f-8c85-65809aaeeb3d)

You can also view Action runs for the `master` branch [here](https://github.com/Taiko2k/Tauon/actions?query=branch%3Amaster), locate the one for your operating system and click on the title (next to the green checkmark):

![image](https://github.com/user-attachments/assets/88ada53e-876c-4800-a331-f02323b35afd)

And then locate the download on the Summary page:

![image](https://github.com/user-attachments/assets/e4a3b202-457a-4ec5-8062-3dc1d08666dd)

For Windows and Linux, extract the downloaded archive (and then the extracted archive file, it is double packed, feature of GitHub CI, unfortunately) and launch the executable.

The archive structure looks similar to this, without the extra top level directories (old screenshot):

![image](https://github.com/user-attachments/assets/b2f52911-43d2-4259-ae0c-0aae29f4f121)

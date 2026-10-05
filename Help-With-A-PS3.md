# Help with a PS3

Got a PS3 with HEN or CFW? You can help us measure how its Cell processor
really behaves. One run took about a second on a slim.

1. Visit [ps3-hwprobe](https://github.com/bucketcomps/ps3-hwprobe) and
   [download the latest release](https://github.com/bucketcomps/ps3-hwprobe/releases/latest).
2. Follow the install and run steps in the
   [probe README](https://github.com/bucketcomps/ps3-hwprobe#run-it) for your HEN/CFW setup.
3. The probe writes `cell_hwprobe.bin` and `cell_hwprobe.bin.sha256` in
   your console's `/dev_hdd0/tmp` directory. Copy both files as the README explains.
4. [Submit your results](https://github.com/bucketcomps/ps3-hwprobe/issues/new?template=submit-results.yml)
   with your model, firmware and a link to those files.

Never send your console serial number, PSID or IDPS. Read the submission form
before sharing anything; only the requested measurements are needed.

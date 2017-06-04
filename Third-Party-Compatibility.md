Third party projects, libraries, and frameworks that (appear to) work OK with tf-coriander. Because tf-coriander is currently based upon Tensorflow 0.11.x, this page should point to specific *versions* of third party things, not just the projects themselves. E.g., the latest commits to Keras almost certainly do not work with tf-coriander (yet); it's better to use a release tag from approximately the same time that 0.11.x was state of the art.

If you don't have answers, but you know of a big framework or project that should be on the list, just add it as a subheading and provide as much information as you have to-hand.

A good way to help is to look back over the git history of a project until approximately the release-dates of 0.12.x, and prefer release-tags if available. If you can download the project and run the test-suite (if any), that'd be ideal. Then, just drop the git commit or git release-tag here. If there's a corresponding PyPI release, please do provide that also!

# Frameworks
## [Keras](https://github.com/fchollet/keras)
`pip install h5py keras==1.1.1` seems to do the trick. This corresponds to a bugfix release soon after the release of TF 0.11, so it is assumed that:

* Compatibility with TF 0.11 was a goal at that time
* Test cases all passed prior to the new version tag

Most test cases pass under TF-Coriander 0.17.3, though one must explicitly install `h5py` as above for model saving and Checkpoints. For some reason Keras 1.1.1 doesn't pull `h5py` as a dependency.

Test Issues:

* There is a segfault in `tests/keras/layers/test_convolutional.py::test_upsampling_3d` which will kill a full-run of `py.test`, so I ran test-cases individually on files and directories.
* There's a segfault in `tests/keras/layers/test_local.py::test_locallyconnected_2d`
* Sometimes, `tests/integration_tests/test_temporal_data_tasks.py` tests will simply freeze during a test case and need to be `pkill`'d. Other times, they run OK, if slowly.

Subjectively I've seen Keras working well initially for some publicly available tutorial code, only to freeze indefinitely at a certain stage during training. I haven't investigated this fully yet (again, not yet ready for an issue), but I suspect memory leakage. It may be a coincidence, but on the few occasions I've seen this happen, LSTM layers have been involved.

## [Sonnet](https://github.com/ibab/sonnet)
_Unknown_

## [TF-Slim]()

# Projects
## [pix2vox](https://github.com/maxorange/pix2vox)
(For example)
_Unknown_

# Libraries
## [Seq2Seq](https://github.com/google/seq2seq)
_Unknown_

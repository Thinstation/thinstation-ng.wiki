Update ThinStation from the host checkout. Your existing chroot, build output, and local configuration can stay in place.

## Staying within the original branch

Finish any running build and use `exit` to leave the chroot. Run Git from the host checkout as the user who owns it.

For a checkout already on `7.4-Stable`, check its status and fetch the update.

```bash
cd thinstation-ng
git status --short --branch
git remote -v
git fetch origin 7.4-Stable && git merge --ff-only --no-overwrite-ignore FETCH_HEAD
```

Use the remote that hosts your `7.4-Stable` branch if it is named something other than `origin`. The two Git commands fetch and fast-forward the branch without making a merge commit or replacing ignored files that overlap the update. A normal source update does not require cleaning the chroot. Existing build output and nonconflicting local edits stay in place.

If Git stops because the branch has diverged or local files overlap an incoming change, review `git status` and save those files before resolving the conflict. For tracked configuration edits, make a local commit or save a copy outside the checkout. Copy any affected untracked or ignored build files you need before moving them out of the way. Then retry the update. Reenter the build environment with `sudo ./setup-chroot` when you’re ready to build.

## Changing to a newer branch

To try a different release alongside an existing build, clone it into a new directory. For example, to start a separate `7.4-Stable` checkout:

```bash
git clone --branch 7.4-Stable https://github.com/Thinstation/thinstation-ng.git thinstation-ng-7.4
```

Copy over the configuration files you need and initialize the build environment in the new directory. Keep the old directory for any previous builds and local changes.

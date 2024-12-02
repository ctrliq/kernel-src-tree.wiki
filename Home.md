Welcome to the CIQ Kernel Source Tree repository.  

This is a multi branch tree with all of CIQ's kernels we maintain from our Rocky LTS's to CentOS Bridge (7.9) and some additional branches for RESF SIG/CLOUD and FIPS (true source of truth is here: [ciq-fips](https://github.com/ciq-rocky-fips/kernel/)).  There may be some more in the future but for now this is our forked maintenance.


## Contributing
We would like to invite anyone who wishes to help out to contribute but there are a couple of asks to start.

### Commit Message Requirements
We have a couple of pieces of internal tooling for the moment to make sure we integrate all our changes into a more traditional `Dist-git` model which is cloned to here: [CIQ LTS DIST GIT](https://github.com/ciq-rocky-lts/kernel)

We have tooling that uses `git cherry-pick -nsx <upstream sha>` underneath, which will create the engineer doing the backport the author of the commit.  We made this decision so that if someone adds any watcher and e-mailer program from the original authors from getting slammed we're restricting that to the participants in this kernel source tree.

In order to make sure we credit the original author and build tooling for ourselves we include the original author in a commit header.

#### **Commit Message Header**
Most of the fields are pretty optional but we will request changes to this if needed.

```
<Original Commit Subject>

#Start CIQ HEADER
(optional ticket) jira VULN-####
(optional feature/cve/bugfix/sync/etc) cve CVE-####-### 
commit-author [Written Name <email>]
commit <original upstream sha>
(required if modification)upstream-diff`
#End CIQ Header

<original commit message body>
```

#### Commit Message Examples
##### "Clean" cherry-pick from upstream

https://github.com/ctrliq/kernel-src-tree/commit/8998df1511050f09e5ee1379e4c099cacdde7434
```
[kernel-src-tree]$ git log 8998df1511050f09e5ee1379e4c099cacdde7434
commit 8998df1511050f09e5ee1379e4c099cacdde7434
Author: Greg Rose <g.v.rose@ciq.com>
Date:   Mon Nov 18 11:41:40 2024 -0800

    mISDN: fix use-after-free bugs in l1oip timer handlers

    jira VULN-168
    cve CVE-2022-3565
    commit-author Duoming Zhou <duoming@zju.edu.cn>
    commit 2568a7e0832ee30b0a351016d03062ab4e0e0a3f

    The l1oip_cleanup() traverses the l1oip_ilist and calls
    release_card() to cleanup module and stack. However,
```

##### Cherry Pick With issues
This is an exmaple of a cherry that went wrong and and explination on why its different than the upstream commit.  In the below example Brett used the `5.14` Kernel Long Term kernel as a reference as well.

https://github.com/ctrliq/kernel-src-tree/commit/35efc690ef85be68dd3b1c93e477f555e28a6af1
```
[kernel-src-tree]$ git log --grep upstream-diff
commit 35efc690ef85be68dd3b1c93e477f555e28a6af1
Author: Brett Mastbergen <bmastbergen@ciq.com>
Date:   Wed Nov 20 12:46:14 2024 -0500

    bpf: Fix crash due to out of bounds access into reg2btf_ids.

    jira VULN-136
    cve CVE-2022-0500
    commit-author Kumar Kartikeya Dwivedi <memxor@gmail.com>
    commit 45ce4b4f9009102cd9f581196d480a59208690c1
    upstream-diff commit 3363bd0cfbb80 ("bpf: Extend kfunc with PTR_TO_CTX, PTR_TO_MEM
                  argument support") was introduced after 5.15 and contains an out of bound
                  reg2btf_ids access. Since that commit hasn't been backported, this patch
                  doesn't include fix to that access. If we backport that commit in future,
                  we need to fix its faulting access as well

    When commit e6ac2450d6de ("bpf: Support bpf program calling kernel function") added
    kfunc support, it defined reg2btf_ids as a cheap way to translate the verifier
    reg type to the appropriate btf_vmlinux BTF ID, however
    commit c25b2ae13603 ("bpf: Replace PTR_TO_XXX_OR_NULL with PTR_TO_XXX | PTR_MAYBE_NULL")
```

### Development 
We do not require a specific methodology for development setting up a PC or VM, however internally we do prioritize the cloud-images for ease of "resetting" the VM if something goes wrong during testing.  More will be added to this table as they become available.

| Name (Distro Version) | Kernel Version Forked | Branch | Cloud Image Location | Additional Notes |
| --------------------- | --------------------- | ------ | -------------------- | ---------------- |
| CentOS Bridge (CBR) ie CentOS 7.9 | `kernel-3.10.0-1160.119.1.el7` | [ciqcbr7_9](https://github.com/ctrliq/kernel-src-tree/tree/ciqcbr7_9) | https://cloud.centos.org/centos/7/images/CentOS-7-x86_64-GenericCloud.qcow2 https://cloud.centos.org/centos/7/images/?C=M;O=D | |
| Rocky LTS 8.6 | `kernel-4.18.0-372.32.1.el8_6` | [ciqlts8_6](https://github.com/ctrliq/kernel-src-tree/tree/ciqlts8_6) | https://download.rockylinux.org/vault/rocky/8.6/images/Rocky-8-GenericCloud-8.6.20220702.0.x86_64.qcow2 https://download.rockylinux.org/vault/rocky/8.6/images/ | |
| Rocky LTS 8.6 - RealTime | `kernel-rt-4.18.0-372.32.1.rt7.189.el8_6` | [ciqlts8_6-rt](https://github.com/ctrliq/kernel-src-tree/tree/ciqlts8_6-rt) | https://download.rockylinux.org/vault/rocky/8.6/images/Rocky-8-GenericCloud-8.6.20220702.0.x86_64.qcow2 https://download.rockylinux.org/vault/rocky/8.6/images/ | |
| FIPS 8 Legacy Compliant (non-certified) | `kernel-4.18.0-425.13.1` | [fips-legacy-8-compliant/4.18.0-425.13.1](https://github.com/ctrliq/kernel-src-tree/tree/fips-legacy-8-compliant/4.18.0-425.13.1) | Note its based off 8.6 but uses the 8.7 there are no public repos for this kernel |
| Rocky LTS 8.8 | `kernel-4.18.0-477.27.1.el8_8` | [rocky8_8-rt](https://github.com/ctrliq/kernel-src-tree/tree/rocky8_8-rt) | https://download.rockylinux.org/vault/rocky/8.8/images/x86_64/Rocky-8-GenericCloud-Base-8.8-20230518.0.x86_64.qcow2 https://download.rockylinux.org/vault/rocky/8.8/images/x86_64/ | You'll have to enable RT kernel inside the VM |
| Rocky LTS 8.8 RealTime | `kernel-rt-4.18.0-477.27.1.rt7.290.el8_8` |  [ciqlts8_8-rt](https://github.com/ctrliq/kernel-src-tree/tree/ciqlts8_8-rt) | [rocky8_8-rt](https://github.com/ctrliq/kernel-src-tree/tree/rocky8_8-rt) | https://download.rockylinux.org/vault/rocky/8.8/images/x86_64/Rocky-8-GenericCloud-Base-8.8-20230518.0.x86_64.qcow2 https://download.rockylinux.org/vault/rocky/8.8/images/x86_64/ | You'll have to enable RT kernel inside the VM | 
| Rocky LTS 9.2 | `kernel-5.14.0-284.30.1.el9_2` | [ciqlts9_2](https://github.com/ctrliq/kernel-src-tree/tree/ciqlts9_2) | https://download.rockylinux.org/vault/rocky/9.2/images/x86_64/Rocky-9-GenericCloud-Base-9.2-20230513.0.x86_64.qcow2 https://download.rockylinux.org/vault/rocky/9.2/images/x86_64/ | |
| Rocky LTS 9.2 RealTime | kernel-rt-5.14.0-284.30.1.rt14.315.el9_2 | [ciqlts9_2-rt](https://github.com/ctrliq/kernel-src-tree/tree/ciqlts9_2-rt) |  https://download.rockylinux.org/vault/rocky/9.2/images/x86_64/Rocky-9-GenericCloud-Base-9.2-20230513.0.x86_64.qcow2 https://download.rockylinux.org/vault/rocky/9.2/images/x86_64/ | You'll have to enable RT kernel inside the VM |
| FIPS 9 Compliant | `kernel-5.14.0-284.30.1.el9_2` | [fips-9-compliant/5.14.0-284.30.1](https://github.com/ctrliq/kernel-src-tree/tree/fips-9-compliant/5.14.0-284.30.1) | https://download.rockylinux.org/vault/rocky/9.2/images/x86_64/Rocky-9-GenericCloud-Base-9.2-20230513.0.x86_64.qcow2 https://download.rockylinux.org/vault/rocky/9.2/images/x86_64/ | Note: There are no public repos for this kernel |

### Testing and Evidence
We have been making judicious use of kernel-selftests, however as it stands currently we do not have them integrated into `github` actions.

We request any Pull request include the evidence of their testing that they've shown due diligence on integration.  We may ask for clarifications and additional testing methodology.  Which we may ask if the contributor is willing to help integrate their testing into out actions for pull requests. 

Example Pull Requests:
* https://github.com/ctrliq/kernel-src-tree/pull/5
* https://github.com/ctrliq/kernel-src-tree/pull/10
* https://github.com/ctrliq/kernel-src-tree/pull/16


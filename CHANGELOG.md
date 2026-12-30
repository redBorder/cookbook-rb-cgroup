cookbook-rb-cgroup CHANGELOG
===============

## 2.2.4

  - Miguel Negrón
    - [0a20bb7] Merge pull request #20 from redBorder/improvement/#28026_cookbook_sbom_deps
  - manegron
    - [ec07098] Add the cookbook dependencies and the installed packages to the SBOM

## 2.2.3

  - Miguel Negrón
    - [80defdd] Merge pull request #19 from redBorder/improvement/#28023_actions_node24
  - manegron
    - [8a2648d] Update the pinned actions to their Node 24 versions

## 2.2.2

  - Miguel Negrón
    - [d4a55f5] Merge pull request #15 from redBorder/improvement/#27985_pin_ci_tools
  - manegron
    - [b6c8dfd] Pin the CI tools and restrict the workflow token

## 2.2.1

  - Miguel Negrón
    - [276bdf5] Merge pull request #14 from redBorder/feature/sbom
  - manegron
    - [276bdf5] Generate the SBOM and the vulnerability report of each release

## 2.2.0

  - Miguel Negrón
    - [3642096] Merge pull request #13 from redBorder/bugfix/cgroup_try_restart_missing_unit
  - manegron
    - [3642096] Merge pull request #13 from redBorder/bugfix/cgroup_try_restart_missing_unit
    - [04fab9a] Only try-restart active units after a cgroup drop-in change

## 2.1.0

  - manegron
    - [c88663b] Restart running services when their cgroup drop-in changes

## 2.0.1

  - manegron
    - [b1bd213] Upload cookbook only if opscode-erchef is active

## 2.0.0

  - Nils
    - [6e5e1d5] reimplement cgroupsv2 with systemd

## 1.0.0

  - Miguel Negrón
    - [98a2a95] Merge pull request #9 from redBorder/improvement/boost_installation_stage_1
    - [98a2a95] Merge pull request #9 from redBorder/improvement/boost_installation_stage_1
    - [52505ae] Fix missing variable
    - [0364c87] Fix missing variable
    - [ee490d0] Merge branch 'master' into improvement/dont_call_cgroup_check_during_installation
    - [effb801] Make check_cgroups optional (true by default)

## 0.0.5

  - Miguel Negrón
    - [1d32b70] Add pre and postun to clean the cookbook

## 0.0.4

  - Miguel Alvarez
    - [2497917] Fix lint issues
    - [0108ee7] Correctly check cgroup config on chef run
  - Miguel Negrón
    - [13310a8] Update README.md
    - [9922fdd] Update rpm.yml
    - [dfb5cb5] Update metadata.rb

0.0.1
-----
[malvads]
- First code

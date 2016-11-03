## Legit

[Legit](http://www.git-legit.org) is a lightweight python wrapper around git. See the website for some of what legit provides.

## Legit Workflow

I use legit to simplify my command-line workflow. You can accomplish the same workflow with github GUI or many other tools that abstract it a bit further. I'm providing this example only to get the discrete steps documented.

0. Start from the repo's master branch

        (buzzfizz) ✔ ~/Source/buzzfizz [master|✔]
        15:34 $ git pull
        Already up-to-date.
        (buzzfizz) ✔ ~/Source/buzzfizz [master|✔]
        15:34 $ git status
        On branch master
        Your branch is up-to-date with 'origin/master'.
        nothing to commit, working tree clean
0. Create a feature branch using the pattern issue#_short_description_of_feature

        (buzzfizz) ✔ ~/Source/buzzfizz [master|✔]
        15:34 $ git sprout 3_working_with_legit
        Branching master to 3_working_with_legit.
        (buzzfizz) ✔ ~/Source/buzzfizz [3_working_with_legit L|✔]
0. Make the desired feature change

        15:35 $ vi README.md
        (buzzfizz) ✔ ~/Source/buzzfizz [3_working_with_legit L|✚ 1]

0. Diff the repo

        15:59 $ git diff
        diff --git a/README.md b/README.md
        index 8aadfb4..4405405 100644
        --- a/README.md
        +++ b/README.md
        @@ -1 +1,3 @@
         # BuzzFizz
        +
        +## Working with GitHub!

0. Stage the file to be committed to the feature branch

        (buzzfizz) ✔ ~/Source/buzzfizz [3_working_with_legit L|✚ 1]
        15:59 $ git add README.md

0. Commit the file

        (buzzfizz) ✔ ~/Source/buzzfizz [3_working_with_legit L|●1]
        15:59 $ git commit -m 'Add comment'
        [3_working_with_legit 9badea6] Add comment
        1 file changed, 2 insertions(+)

0. Push the feature branch to github (the remote origin)

        (buzzfizz) ✔ ~/Source/buzzfizz [3_working_with_legit L|✔]
        15:59 $ git push
        fatal: The current branch 3_working_with_legit has no upstream branch.
        To push the current branch and set the remote as upstream, use

            git push --set-upstream origin 3_working_with_legit

        (buzzfizz) ✘-128 ~/Source/buzzfizz [3_working_with_legit L|✔]
        15:59 $     git push --set-upstream origin 3_working_with_legit
        Counting objects: 3, done.
        Delta compression using up to 4 threads.
        Compressing objects: 100% (2/2), done.
        Writing objects: 100% (3/3), 288 bytes | 0 bytes/s, done.
        Total 3 (delta 1), reused 0 (delta 0)
        remote: Resolving deltas: 100% (1/1), completed with 1 local objects.
        To github.com:davidthewatson/buzzfizz.git
         * [new branch]      3_working_with_legit -> 3_working_with_legit
        Branch 3_working_with_legit set up to track remote branch 3_working_with_legit from origin.

At this point, we've completed the feature branch and we need to create a pull request and hand off to our reviewer(s). That process can be completed entirely on github. It can also be done via git, but that is beyond the scope of this document.

0. First, we open a pull request. Github knows that we have pushed branches that differ from master in some way and will give us the option to create pull requests for any of the branches that differ from master.
![](https://lh3.googleusercontent.com/WaUtxqfkeWE0u0nTqX0iEF1V91FnvMKCypOiaLP9PerACOpaW3I4WtYCv6hWzgYLtykmC00DJogegWUt31_cwYDBSl8Ng6H8pDUi0b1uEsjyWuw18raprwQohk1tKWJdeJJvPlM2Wx7nEE0pzc56BNMcDUkN7bZtwatGrHjJbhVHKLKHharEDRTxM03-lKFd7oSiGmdAF0kvP94gcM7IekLgNLf6mJbnBLFMGKf1KKeCUInbtNjv_XTEG3u3uG6Mb9r7LcHWCUCp7k-gY762rJvCcoNlqfhdEU8Xgkg_nzYYHmo3D_kubL_ElRnmKuCYu04gFDcJbGM5mX1ydhkdXRln3pEVp3h8B0YaexuJzHWzPc1wi9_65TrDpuItLgQopiDfOCunPrdbtAiUtjCZtmhfiTaMQKuhh29K1orIH38nI1iZWtk4B44o4h93tDqKv1gvcZkgC8TMpELqYKP3PQN44VraeEkbLCpj486xoRnWfN1aY6Jh1Tvu-y-SKaotMMpeHp8VPKzFEupiSQuCeaB4rw1PI8TmAuh9FIbRTmzR0ZvPb91WWjv4mgY2XWiPtNRh9oWVZcwHTIBFMShxjsWzqzFQaNDNaVG12pkflAI6PRjDSw=w1024-h431-no)
0. After hitting *Compare and Pull Request*, we are presented with a dialog to create the pull request:
![Open a pull request](https://lh3.googleusercontent.com/oXjoKJf6IZMoEl638F1miUZ6P97Y5tBE7Vh1Y7CuXZtIcN-v_Va9FLqZ8SgITLPG0x57lGJdwCE1qQWyIZ8At5ofBVO3SstoT4gQqKTIeAnAis2VRaqULHTfj1yNf9f4SjekFkJL_dOS5mC8t_RI0iF7Q9odzW4V72_1_eZxzI0pecvV_6Q_Cv2UNPLZ0R1YJFwNPfI_bbDRiMWCdHiWNFb5cWTAiQcJUjR8wN5N9fywqVTVmenMReCsMSo4NUPz1OU8CkvFrXSc3Lr67SZTRP4pbf66NhFxMuflyFJNcdyKGmNuDRFR0DTXemygnmRKPnObk-usqpy7ZIXNpOZtNMkaDHrFnkzyczQf7BeLjh7VWJKtfPDgPzdl7K3Q4EIGkbsESsn8d5DDTSt51w4G0vWWNMXe7NHuWvRJj8XnN1YWecB30OxZHQNeiobJvgTsb_n-hI1XTDIJQjZBhj3WOjs2ja0CXvLs9GoHFiM1xpE9g5baEDIvELvhTGiHLH7W6AS2otla4dvLxoGARsJSFb4PaY376AsJchxvkAZD4XAk4CnrqIox5-fhx-yQGKu7BuTw9P5MeG-NCkg4jg2PLDUWi1ZkzUQobbugCFycv-vfvmU9Rw=w1032-h723-no)
0. Once the pull request is created, assign reviewers via the assignees button at the right:
![](https://lh3.googleusercontent.com/mIHVQcHVOVaZ7nsPv1YAhnKXltVuQAtbfLvRPjki-Z2nEG45-PNr3TO9fJmWtmk4GuThbmJGSBctfxHz0gtLFr8TNgfiVbeE04ZnH2RNbvBgyp0Y3PNP4kEeq9h0RqOaB2AUY1BVidrFBEcixKZrPEERNyVfc-o33gHLG7ZR2tqRPX6-DA8LNYgQ4ybjkdEy9Rq0lKSDOZOJQcCTblWcR0CNqxT1hvo7X3B3of8s9qrQyf9ogtk-nY9ZYfBPR1GHE7w9lEOjsL5BBie_WBr6WPpGNN0_LXTbx7kxlqKPXsJsDbPsE1pmRi-vFYj57NTxN2u-m8Jb2bbkV77_WoBTjHw98gMeZRP4Rdy8BDLu96kFbMbHkHU96iwwJJVRSAvGJUMAh3US3AynS0-A-cjQjte2iZg6coIW-qSDYguu6pnwP_j0zk3V29apfLd9kIuEs1UITFrhDSr5piT8hnzCuBOe3YoO8qJhgEAcsQIoeqdQeQvhYsUMGkAXeJCzdAWcUeWIhNZTqGXY8xn1kd4H0rzvfmwBjZhDindc3GWaffUjrWLpNNiLVeiev32E7CGQUxz3E-oMh7RzHyxVgMY-VyT09S88VsH8Sg6fRZzelH9PGL2I1Q=w1041-h736-no)
0. The reviewer starts a review by clicking the files changed tab and then mousing over the line to be commented and clicking the blue + button, github will respond by asking you to confirm starting a review and allowing you to comment on the line post-confirmation:
![start a review](https://lh3.googleusercontent.com/OU93Ua2aZZhWt_v1cc__b5DQCHRi0l5lPi69dY40xLsdO4l_wGU22Jfe8u2m3SIO2fyF8Nmx8bCqTtX46FAX5BYLpU91I5Dxg4V_bnsVObKwtnYHhswGZK_1g0ep_ZksDrqF-rULhb1LSrX0vlCwdzQsf_Wu_zrmg1kyw1ktqJtgX22Z-OOMMP-ugtm04ZGQhikxBCMk5vlNpLhJvBIOIvgo02FDyMKXHPgmlPg4l3pEbNwDq0b_DNJAAmGWyRX26pc0WYxqA2pBkqexoecsukbzt4U9MRNAXzFLw6G1RpFSSpIZv2m4DFnVdbEc6gGIDgMnwAiRUQNf5v6fMj4sTos1iQUMjW40y_qe0Bbe3QpT5Om40sixD6YMJvs2RrDgD9DClEWY_d2d3Dzi9DdhjhHhlwVPm_HrT3enRiWci9OgZ_vY5lKzGr-fMG7j0N4eLwa2xh1Ki5P15T4kxTR99RnTgNDb8wBMmGoLw26vfeKQxTcFD8n_Fh2TIUbyycvmEmeQOskGRI-7WlqOWw0fy_fuX-_XEo18rSsrGjWy1lu6UEElEzwASqIkNDFwkQs6aUFl5GjpXOIVs9r0V03_kLl62lIrH8uE5zpA218VgqSQ2zjb8w=w1030-h762-no)
0. After adding a comment, the review looks like this:
![commente added](https://lh3.googleusercontent.com/3CLEY3TQfkNtif3ethX5z2WJ1rCJnLZKhwV_wxvqbqDOHlhwvLYPkzfnmUl7Vu0AOlTacqIGf4h3vxYSEp_L7-IHG5Ueh2HL4p20H1voKgNl9zOJGemjD22z2iW-cXZco7LSaVia7fvnUB2AGFoPMRQrwqR3miJe8CReBaKUKG7xK5o6OPAE4njx9oA-NpP4jeGTRy7EgxM_kWAdjgl-rnGXMvEHFugqGF5ZWZIL-uoa5UQfgD75SO6iD-Tqx0XW5L3qpLf1wsMSYeDlDg59DBOFUrj7Z4EBbcVs8w7Zi7NZrsAdxflsG2BSEJMGyhXkOoxNWSATvEi8nLpCwaIHia6A_rU2L0_0_FUU1NUfrxYKpIUYajAIt51DqWjdzbsN_O7I1iWOvsAWdov85NEzh8ZdSpLrGAMRqOrKISi9ZxJD7XMArE105zIeQqFqOr6C_Gg6J1iLIHlCnix_YT4E47IXLo_jsDM1gFp_CXNRgvGgJJZcwFZJFF9UIVTFxHboqxMVoktXjepcXgOuppWzEx3wh7HcTKPUdLyjXpc9Sue_sG_PFdW2Ad61epWHmyYY_2aTlXE9-NTX9VXBu9PHPIfvkaAw7rgzzWh5AKfePPmrZzYKGA=w1073-h756-no)
0. When you are finished, hit the review changes drop-down and confirm that you want to submit the review. Typically, you will want to either approve or request changes. Approval is usually indicated in text by the abbreviation LGTM (Looks Good To Me).
![](https://lh3.googleusercontent.com/PXPaEB7U1Yqh7gIm4g57pjhMu52voRNIZ3EWzrFi41lZxv7g3Ah5cDRR662bHplR8J0t9SoLxRCygGuqp1DXGargFDiSJmB_MMHNx8RwzsV8OrSPj_TlzT73Ow1nLTWC-coZIldcCJZCoxIW0LpAwwAu_DmDVSnOvTHNjt_4gKUNvhRCPMtpM_FB7n2v2ekkZJ6EgM-_f4a9i1IatUAnpsQgqoCYf01aslvj3gWLiE_WWyowMKV-vvuUpXFvA__9db7IhMpYe8WxZQ11JbKOTs5XBIYbYNcBFzhsTokJ3uY9l5evX1MY5EOT8Jr6KzdlhVKTDLjz2ftn-V3Qfh5gQlpftJcfmLIi0PHKNvTlJSrYcrTEbLsQ6XZs1WCRgFAosIK_dlYO8doXl1XDqYjHTif0U4Qa1BfU_vkEEfZaLJ-PxsnhGVPJ0C1h1Y2pbCnU3NTGcTpG691dfI0eKJlpSz4M6FwfOhgmONl9ELL6OjXoXKMwljGbHCIM7Md9HUGsQLoB748FvZoUMUSCEhkqxGBWZLGhA5-9IPT9x4cs1r3SbuT_EtBdKOk_SyfRK4sgCzJCrJ8ctgJiXm8XrC-yofejpdSx07sJWP_yh3GwS7e9OotjEw=w1073-h785-no)
0. At this point, the author of the code receives the pull request and either responds by fixing items in the requested changes, or simply merges the pull request if it's been approved by all reviewers.
![](https://lh3.googleusercontent.com/P3dCDk3uBdU52Liv0q5kBgXZP9oRynHeiQ97YeQrAr80_8lM1ra3bucZzjrrRq0L4ehzA9aflcvaXRXl7SyvgXJ7gFAzZKljj3_pxJPjBB8rEd9QlHfKEbHtJthRo-2xdar-i9jr5nFfUrH2kfw62TlKoGGGaDKbUOCU1kaFfQR_wehWLLrR7ke7sWF227tECVQF0ay2ZW7VoadB0aUDDTX6e3UIw8r1zwqmDbgKDHr61qqSerJaVfJmP-bxM1FhqHhrJ5x5zG77aEASCZquLtncuRiYTV1atzUi1LbDZ4TETJhihwVltKWoRIUYpINx2nPwCkk5InbWlpokFdEgs2MB1YJ1QU2eM-jForpY9h-coAHvoU2_KEMuAVVwN_xTBm8rX6Nl1tNEBmLK1fAYSETHR0c9LLOC71OINoZx1ouilQaLt3DURoIoKfyI-g7hnfUSG-ypbarBEjCu7qnbZs5Ozr8vVrFVoq4i_wjrjofR-VYQ2L_GNrJSMj5EGYMQH_cttDIogQ8l3h2FEHBpsbqmUkwpsVn-rw93DvvTRqEKsy1NzzT21jL66_H-Cm7n6iMThSLL_uvxIV9H-QDFHT6ji-HXY-F9MwOx4TTO2u9lMNYB3Q=w1154-h1243-no)
0. After the code has been merged, the author should delete the feature branch, since the code lives in the master branch now:
![](https://lh3.googleusercontent.com/-Rni6BXs7ucVSZWANlZUYbPl3L9VD2Xi7SvSJw_T4W7lDhZx33PKX4tSNw738Cm0LNfYyh77xu7WGo53ivhtf4fw4-2O1miMIeOaFOFs7Py8p4-8Hd8bMUw8hhHJNdeXwOEvuDWnKBAsXJDgLe-pH5IUwt2EDTGu23B1bGM_RgvsAapA8CefLDF9HgstN0Eng0avw_9NjsFWU545P9a1SEfta0v9u65WAC1zzp7rTrdb4ktkas6v_V-6k0E_wsCzpR2Ebt8n9BWRawSHRJbphnd_lNEg-k23OqESkliPNyL2g-qoCFihcUN5eQ-r1r6kN7GsYhei-Q0KMknndQRc_I5L0rDJgTtV5iypnUv1ojRd2NVgNJNuUgEQxdVYAYXQxRUPgT3EM2rPUlCTsFdS4M5D1sFUS2BAUk4cYgT77528v4-AtDTsUVS-AXWWgL9tJrGrwXjfuvDoW8G2erzpeoC89vo8OQ1Z0-UhYJQvYOeW_gN8S99eMhR_SiYfHSHCagq5pMnPlPfdfz-vUzVog8L12YVPK83nA-873rmLUKW20qupCxsiUWGo8I7ZqkQVAhqZteqvnstTpuOA704AjIB1bI16vgsfWwxBkM5bo1Z8YzEa7Q=w1142-h1269-no)

At this point, the code has been merged from the feature branch into the master branch and there is a complete audit trail of the changes and code commentary available by accessing the pull requests tab and searching for closed pull requests. This may be useful for audit compliance and the like.
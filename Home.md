Welcome to the hackintosh-p751zm wiki!

## Notes

- Nothing special, used the imac13,2 smbios since it was most similar to my cpu. I dont have an ssdt and i domt think i have powermanagment though, so waiting on info on how to make the ssdt and if i need a fake cpuid
    - Because the 8100 is basically a 7400.
    - oops, i meant an imac18,2.
    - Coffee Lake works fine as architecture remained the same as Kaby Lake. No need to Fake IDs except for UHD630 graphics. Everythings working OOB. I used 18,3. Of course AppleGraphicsDevice policy has to be patched with all Retina,5K, 4K SMBIOS to avoid black screen on startup.
- Not High sierra but.. I'm running 10.12.6 on an 8600K + Asus ROG Z370-I. The install was relatively painless. I had to use VoodooHDA for audio and Mausi for ethernet, other than that no issues. All 6 cpu cores are detected but the name of the actual cpu is not. C-states seem to be working anyways though.


## Links

- https://www.reddit.com/r/hackintosh/comments/76lsog/success_sierra_10126_onto_coffee_lake_i78700/
- https://www.tonymacx86.com/members/pastrychef.816738/
- https://www.tonymacx86.com/threads/intel-core-i7-7820x-processor-it-s-working-well-in-hackintosh.230647/page-4#post-1634508
- https://www.tonymacx86.com/threads/coffee-lake-i7-8700k-asus-prime-z370-a-attempt.235475/
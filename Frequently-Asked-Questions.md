**1. How do I get involved and stay up to date besides checking in on this Git?**

The project devs also maintain a ('user forum' [link:forum]) that has fairly comprehensive updates, guides, build info, and additional info for community members. Also, check out [the External Resources page](https://github.com/insurgent-industry/GGFlex/wiki/External-Resources) for more community resources and meeting spaces.

**2. The project outline say that there are 'several variances' from the production Ghost Gunner. Besides the frame, spindle choice, and 3D printed parts, are there any other changes?**

Yes. The X-axis has been moved approximately 12mm downward to account for the center of the spindle drifting lower (as the trim router motor is bigger than the production GG2 spindle), and the centers of the Z and X axes have also moved slightly to allow better fit of steppers, idlers, and carriages. The ballscrews used in the X and Z axes are slightly different from the production GG2 and result in 10mm and 15mm less travel respectively. All three axes' linear shafts vary slightly in length, as the production Ghost Gunner's dimensions were converted from fractional inches to metric (resulting in some nasty metric measurements), and these parts are originally metric in the FLEX.

**3. Will the FLEX run DDCut?**

Yes and no. The FLEX is technically only a hardware solution and the basic implementation of the project does not contain the controller required to actually translate G-code to the pulses that drive the motors. Since the proliferation of the Arduino IDE and wider Open Source ecosystem in the early 2010's, these controllers have become increasingly varied. If a user wishes to run DDCut as their 'PC Host Software', there are specific forks of the FLEX project that will allow them to select and integrate the proper controller. See [DDcut Integration](https://github.com/insurgent-industry/GGFlex/wiki/DDCut-Integration) for more details.

**4. Why doesn't the project include a DDCut compatible controller by default?**

The original GG1 and GG2 controllers are somewhat outdated, while the current production GRBLDC board is relatively difficult and/or expensive to source. Both iterations of hardware also are only semi-Open Source, as the .hex files for the firmwares are available but not the underlying source code. If the FLEX does implement a dedicated controller package in the future, it will be one of a variety of Open Source offerings currently in use in the wider OSH community (to be provided in both its source and post-compiled formats). Also, as the FLEX project is already actively integrating a fourth axis (which is not supported in the DDCut or GG Firmwares) and the devs strongly want to use 'offline' GRBL implementations (not requiring a host PC), it is unlikely that the hardware package would be physically compatible with DDCut.

**5. It sounds like you're trying to discredit, criticize, or compete with DD's projects and products...**

Not at all! DD pioneered the first and best implementation of this CNC machining concept, and we have the utmost respect for their initial development and contributions to the community in making their machine Open Source Hardware. However, as Open Source Hardware, that development is open to community modification and input. In light of some changes to this community in the last few years, we saw a necessity in making a version of the GG that can be assembled from more readily available and modular parts. DD's implementation remains the most immediate, hassle-free method of getting a working machine going. The FLEX is more of an insurance policy that the underlying technology can never be completely erased because it is more widely decentralized and accessible to folks who may not always have access to DD's excellent factory products.

**6. Did you just imply that the FLEX involves some hassles?...**

Honestly, yes. Building these sorts of machines and learning how they operate definitely has a learning curve. Getting good results out of a machine like this requires patience and some trial and error. We've done our best to make the process of building and operating the FLEX as simple and accessible as possible, but as we hinted at above, the factory GG will -always- be the more immediate and hassle-free solution.

**7. What if I can't or don't want to build my own, or if I can't find the parts required?**

Ideally by making this technology as accessible as possible, many different builders, manufacturers, and suppliers will join in and help support the project and our community. If all goes well, we anticipate a decent sized marketplace where you can buy complete parts kits, already completed new and used machines, or the paid services of a skilled builder all with relative ease. We encourage everyone who might be interested to get involved and help spread this technology; as always, it is completely Open Source, so you're free to share any and all of it with anyone you want... even for commercial purposes! The more input and momentum the project gains, the more readily accessible it becomes for everyone.

**8. What materials can the FLEX machine?**

 More or less all the same as the production GG, thought this varies based on the toolhead that is selected. At a basic level, this includes industry standard thermoset polymers like acrylic, HDPE, and PVC, more specialty or engineering polymers like acetal and ABS, organic materials like fiber composites and wood, soft metals like aluminum, brass, and nickel, and specialty materials like machinable wax and copper-clad PCB's.

**9. What about steel?**

The FLEX frame and motion components are rigid enough to machine mild steel in light passes, but we encourage anyone wanting to undertake a steel project to wait until we have completed implementation of a low-RPM spindle and officially added its design to the project.

**10. Where do I find job files and ready-to-run G-code?**

The only job files we will include with the official distribution of the FLEX are for manufacturing parts used in the FLEX itself. This concept is one of the main development goals of the project – bringing it into compliance with [the RepRap hardware standards](https://reprap.org/wiki/RepRap). Outside of that, the community forums and various file hosting sites are excellent sources; check out [External Resources](https://github.com/insurgent-industry/GGFlex/wiki/External-Resources) for links to the biggest current repositories.

**11. You also mentioned laser engraving, fused filament 3D printing, and grinding?**

Yes; another of the reasons we haven't included an official controller implementation (yet!) is that we are considering all the different roles the FLEX may be used to fill. 3D printer control boards are readily available in various formats and can easily be used as the hardware level of controls for the FLEX. Laser engraving can typically be pulled off with a 3D printer control board but with some caveats. Grinding support will likely be officially added along with the 4th axis and low-RPM spindle updates, as proper control of grinding tools should feature both. In the mean time we encourage people to test out different controllers and toolhead options; we've included a modular, through-hole mount toolhead that can be used to mount pretty much any 3D printed tool holder to the Z-carriage.

**12. Okay, I'm setting up my own controller of preference. Where do I find the configs and parameters?**

Depending on the firmware you're using, you may need to modify it yourself. If the board is a common choice and configurations are available, they will be listed at [Soft Configuration](https://github.com/insurgent-industry/GGFlex/wiki/Soft-Configuration). Otherwise, software parameters are listed on that same page, while mechanical parameters will be listed at [Specifications](https://github.com/insurgent-industry/GGFlex/wiki/Specifications).

**13. What's the build envelope of the machine?**

Check out [Specifications](https://github.com/insurgent-industry/GGFlex/wiki/Specifications).

**14. You say that the build envelope can be increased, how is that done?**

Because the FLEX is built of aluminum extrusion and commonly available motion components, it is... well... flexible. Users can swap in longer extrusion lengths, linear motion shafts, and ballscrew units to increase the size of the X and Y axes with minimal hassle. Look at [Upgrading](https://github.com/insurgent-industry/GGFlex/wiki/Upgrading) for recommended maximums and common swaps.

**15. I'm milling aluminum and something tells me that the chips being thrown into the ballscrew assemblies aren't a good thing...**

Well, you're not wrong. If you're only milling a few pieces here and there, vacuum and wipe off the jigs and motion components between jobs. The seals on the ballscrew nuts are a high quality and tightly-fit PTFE that tends to resist chip and dust intrusion into the actual nut races. As long as you don't have ridiculous piles of sharp chips building up on the ballscrew housings, they will be fine for medium duty. If you're doing heavier duty work on this machine (or if your job involves grinding or milling material that introduces abrasives to ballscrews!) check out the Quality of Life parts for shield and guards to help keep important motion components clean.

**16. The DD machines have those shields as the stock option!**

Yup, as mentioned above, theirs is the more hassle-free and quality option. Ours is the cheap, accessible, and modular one. That modularity means the shields are available though, and fairly straightforward parts to print...

**17. How can I make suggestions for future development?**

Contact one of our devs directly, start a poll on a user or community forum, do it yourself and fork the project to get our attention... whatever suits your needs and abilities! We prioritize development based on wider community needs and input, so the more preparatory work and support from other members that you can provide with the suggestion, the more likely we are to include it in the official distribution and put more manpower behind it.

**18. How do I become a dev?**

Contact [insurgent-industry](https://github.com/insurgent-industry) directly. Be prepared to offer up a resume or portfolio of other work within manufacturing, tech, and open source circles if you haven't been active in related development or community fora for the project.

**19. What is the best source for hardware?**

While we don't allow advertising or promotion or general favoritism when it comes to sourcing parts, our one exception is [EEM-LLC](https://github.com/EEMLLC), who was our lead mechanical dev in initial phases of the project and does this sort of stuff as his day job. He is a contractual consultant who maintains a small storefront selling robotics and automation parts, and he has been an incredible resource throughout development. If you get the chance we encourage you to support his business as it indirectly yet greatly helps our community.
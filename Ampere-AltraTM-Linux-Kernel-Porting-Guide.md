


![Ampere Computing](https://avatars2.githubusercontent.com/u/34519842?s=400&u=1d29afaac44f477cbb0226139ec83f73faefe154&v=4)

<div class="WordSection1">
<p class="MsoNormal" style="text-align: center;" align="center"><strong><span style="font-size: 24.0pt; color: black;">Ampere Altra<sup>TM</sup> Linux Kernel Porting Guide</span></strong></p>
<p class="MsoNormal">&nbsp;</p>
<p class="MsoNormal"><a name="_Toc517697715"></a><a name="_Toc511918938"></a><strong><span style="font-size: 24.0pt; color: black;">Introduction</span></strong></p>
<p class="MsoNormal"><span style="color: black;">This guide provides information regarding Linux kernel features and patches that apply to the Ampere Altra<sup>TM</sup> SoC. It provides a guideline regarding accepted, posted, and pending but unposted kernel patches that may assist developers in porting their kernels to support Ampere Altra features.</span></p>
<p class="MsoNormal">&nbsp;</p>
<p class="MsoNormal"><span style="color: black;">This document assumes a stock Linux kernel version 4.18 base, which can be found here:&nbsp;</span><a href="https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/"><span style="color: blue;">https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/</span></a><span style="color: black;"> .</span></p>
<p class="MsoNormal">&nbsp;</p>
<p class="MsoNormal"><span style="color: black;">For any question, please contact the Ampere support team: </span><a href="mailto:support@amperecomputing.com"><span style="color: blue;">support@amperecomputing.com</span></a></p>
<p class="MsoNormal">&nbsp;</p>
<p class="MsoNormal"><span style="color: black;">Note: the eMag kernel wiki has been moved here: </span><a href="https://github.com/AmpereComputing/ampere-centos-kernel/wiki/Ampere-CentOS-7.5-Kernel-wiki"><span style="color: blue;">https://github.com/AmpereComputing/ampere-centos-kernel/wiki/Ampere-CentOS-7.5-Kernel-wiki</span></a></p>
<p class="MsoNormal">&nbsp;</p>
<p class="MsoNormal"><a name="_Toc517697716"></a><a name="_Toc511918939"></a><strong><span style="font-size: 24.0pt; color: black;">Linux Kernel Features</span></strong></p>
<p class="MsoNormal">&nbsp;</p>
<p class="MsoNormal"><span style="color: black;">The majority of Ampere Altra SoC features are already part of the 4.18 kernel. There is no additional high-level feature missing as of this writing. Note that there are supporting platform functionality (i.e USB, etc.) that require backporting to 4.18 (see below).</span></p>
<p class="MsoNormal" style="line-height: 106%;"><a name="_Toc517697717"></a><a name="_Toc511918940"></a><strong><span style="font-size: 24.0pt; line-height: 106%; color: black;">&nbsp;</span></strong></p>
<p class="MsoNormal" style="line-height: 106%;"><strong><span style="font-size: 24.0pt; line-height: 106%; color: black;">SoC Kernel Repositories</span></strong></p>
<p class="MsoNormal" style="line-height: 106%;">&nbsp;</p>
<p class="MsoNormal"><span style="color: black;">The table below shows the repositories for the Ampere Altra kernel, which are based on the stock CentOS Linux kernel.</span></p>
<p class="MsoNormal">&nbsp;</p>
<table class="MsoNormalTable" style="width: 477.75pt; margin-left: 5.4pt; border-collapse: collapse;" border="0" width="637" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td style="width: 261.75pt; border-top: #F79646; border-left: #F79646; border-bottom: #000001; border-right: #000001; border-style: solid; border-width: 1.0pt; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="349">
<p class="MsoNormal"><strong>Repositories</strong></p>
</td>
<td style="width: 215.95pt; border-top: solid #F79646 1.0pt; border-left: none; border-bottom: solid #000001 1.0pt; border-right: solid #F79646 1.0pt; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="288">
<p class="MsoNormal"><strong><span style="color: black;">Comment</span></strong></p>
</td>
</tr>
<tr style="height: 27.85pt;">
<td style="width: 261.75pt; border-top: none; border-left: solid #F79646 1.0pt; border-bottom: solid #000001 1.0pt; border-right: solid #000001 1.0pt; padding: 0in 5.4pt 0in 4.9pt; height: 27.85pt;" valign="top" width="349">
<p class="MsoNormal"><a href="https://github.com/AmpereComputing/ampere-centos-kernel"><span class="internetlink"><span style="color: blue;">https://github.com/AmpereComputing/ampere-altra-kernel</span></span></a><span class="internetlink"><span style="color: blue;"></p>
</td>
<td style="width: 215.95pt; border-top: none; border-left: none; border-bottom: solid #000001 1.0pt; border-right: solid #F79646 1.0pt; padding: 0in 5.4pt 0in 4.9pt; height: 27.85pt;" valign="top" width="288">
<p class="MsoNormal"><span style="color: black;">Ampere Altra kernel GIT repository- Branch amp-altra-8.0-kernel:</span></p>
<p class="MsoNormal"><span style="color: black;">kernel 4.18 for Ampere Altra</span></p>
</td>
</tr>
<tr>
<td style="width: 261.75pt; border-top: none; border-left: solid #F79646 1.0pt; border-bottom: solid #F79646 1.0pt; border-right: solid #000001 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="349">
<p class="MsoNormal"><a href="https://github.com/AmpereComputing/ampere-centos-build"><span class="internetlink"><span style="color: blue;">https://github.com/AmpereComputing/ampere-altra-build</span></span></a><span class="internetlink"><span style="color: blue;"></p>
</td>
<td style="width: 215.95pt; border-top: none; border-left: none; border-bottom: solid #F79646 1.0pt; border-right: solid #F79646 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="288">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">Ampere Altra kernel RPM compiling GIT repository- Branch ampere-altra-8.0-build: kernel 4.18 RPM&rsquo;s for Ampere Altra</span></p>
</td>
</tr>
</tbody>
</table>
<p class="MsoNormal"><strong><span style="font-size: 24.0pt; color: black;">&nbsp;</span></strong></p>
<p class="MsoNormal"><a name="_Toc517697718"></a><a name="_Toc511918941"></a><strong><span style="font-size: 24.0pt; color: black;">Kernel Configuration</span></strong></p>
<p class="MsoNormal">&nbsp;</p>
<p class="MsoNormal"><span style="color: black;">There is no Ampere Altra kernel specific configuration file, it relies on the default configuration. In general, the default will include all that is needed. You can confirm that all required drivers are included by cross checking with the table below.</span></p>
<p class="MsoNormal">&nbsp;</p>
<table class="MsoNormalTable" style="width: 478.5pt; margin-left: 5.4pt; border-collapse: collapse; border: none;" border="1" width="638" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td style="width: 244.35pt; border: solid #ED7D31 1.0pt; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="326">
<p class="MsoNormal"><strong><span style="color: black;">Kernel Configuration</span></strong></p>
</td>
<td style="width: 234.15pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="312">
<p class="MsoNormal"><strong><span style="color: black;">Comment</span></strong></p>
</td>
</tr>
<tr>
<td style="width: 244.35pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="326">
<p class="MsoNormal"><span style="color: black;">CONFIG_SENSORS_XGENE</span></p>
</td>
<td style="width: 234.15pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="312">
<p class="MsoNormal"><span style="color: black;">SoC temperature/power sensors driver</span></p>
</td>
</tr>
<tr>
<td style="width: 244.35pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="326">
<p class="MsoNormal"><span style="color: black;">CONFIG_I2C_XGENE_SLIMPRO</span></p>
</td>
<td style="width: 234.15pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="312">
<p class="MsoNormal"><span style="color: black;">I2C interface driver to boot processor</span></p>
</td>
</tr>
<tr>
<td style="width: 244.35pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="326">
<p class="MsoNormal"><span style="color: black;">CONFIG_I2C_DESIGNWARE_PLATFORM</span></p>
</td>
<td style="width: 234.15pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="312">
<p class="MsoNormal"><span style="color: black;">I2C driver for bus directly expose to the OS</span></p>
</td>
</tr>
<tr>
<td style="width: 244.35pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="326">
<p class="MsoNormal"><span style="color: black;">CONFIG_I2C_DESIGNWARE_CORE</span></p>
</td>
<td style="width: 234.15pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="312">
<p class="MsoNormal"><span style="color: black;">I2C driver for bus directly expose to the OS</span></p>
</td>
</tr>
<tr>
<td style="width: 244.35pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="326">
<p class="MsoNormal"><span style="color: black;">CONFIG_SERIAL_AMBA_PL011</span></p>
</td>
<td style="width: 234.15pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="312">
<p class="MsoNormal"><span style="color: black;">Serial console driver</span></p>
</td>
</tr>
<tr>
<td style="width: 244.35pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="326">
<p class="MsoNormal"><span style="color: black;">CONFIG_SERIAL_AMBA_PL011_CONSOLE</span></p>
</td>
<td style="width: 234.15pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="312">
<p class="MsoNormal"><span style="color: black;">Serial console driver</span></p>
</td>
</tr>
<tr>
<td style="width: 244.35pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="326">
<p class="MsoNormal"><span style="color: black;">CONFIG_ACPI_BUTTON</span></p>
</td>
<td style="width: 234.15pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="312">
<p class="MsoNormal"><span style="color: black;">Require for power off support</span></p>
</td>
</tr>
<tr>
<td style="width: 244.35pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="326">
<p class="MsoNormal"><span style="color: black;">CONFIG_ACPI_XXXX</span></p>
</td>
<td style="width: 234.15pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="312">
<p class="MsoNormal"><span style="color: black;">General ACPI support configuration</span></p>
</td>
</tr>
<tr>
<td style="width: 244.35pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="326">
<p class="MsoNormal"><span style="color: black;">CONFIG_ARM64</span></p>
</td>
<td style="width: 234.15pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="312">
<p class="MsoNormal"><span style="color: black;">General ARM64 support</span></p>
</td>
</tr>
<tr>
<td style="width: 244.35pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="326">
<p class="MsoNormal"><span style="color: black;">CONFIG_PCI</span></p>
</td>
<td style="width: 234.15pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="312">
<p class="MsoNormal"><span style="color: black;">General PCIe support</span></p>
</td>
</tr>
</tbody>
</table>
<p class="MsoNormal"><a name="_Toc517697719"></a><a name="_Toc511918942"></a><strong><span style="font-size: 24.0pt; color: black;">&nbsp;</span></strong></p>
<p class="MsoNormal"><strong><span style="font-size: 24.0pt; color: black;">Ampere Altra Patches</span></strong></p>
<p class="MsoNormal"><span style="color: black;">&nbsp;</span></p>
<p class="MsoNormal"><span style="color: black;">This section describes all patches related to Ampere Altra. In general, all patches are targeted for upstream. The only exception is patch marked with &ldquo;NOUPSTREAM&rdquo;.</span><a name="_msoanchor_1"></a><a href="#_msocom_1">[MM1]</a>&nbsp;<span style="color: black;"> These patches - with no intention to upstream - may have one or more of the following reasons:</span></p>
<p class="MsoNormal" style="margin-left: .5in; text-indent: -.25in;"><span style="color: black;">●</span><span style="font-size: 7.0pt; color: black;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="color: black;">Back ported patch and not applicable for upstream</span></p>
<p class="MsoNormal" style="margin-left: .5in; text-indent: -.25in;">&nbsp;</p>
<p class="MsoNormal" style="margin-left: .5in; text-indent: -.25in;"><span style="color: black;">●</span><span style="font-size: 7.0pt; color: black;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="color: black;">Patch will never be accepted upstream as there is another solution in-flight</span></p>
<p class="MsoNormal" style="margin-left: .5in; text-indent: -.25in;">&nbsp;</p>
<p class="MsoNormal" style="margin-left: .5in; text-indent: -.25in;"><span style="color: black;">●</span><span style="font-size: 7.0pt; color: black;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="color: black;">Patch applicable to a specific individual and have no overall benefit to all or to the maintainer</span></p>
<p class="MsoNormal" style="margin-left: .5in; text-indent: -.25in;"><span style="color: black;">&nbsp;</span></p>
<p class="MsoNormal" style="margin-left: .5in; text-indent: -.25in;"><span style="color: black;">● Patch will never be accepted upstream but may be beneficial to a specific version of the kernel</span></p>
<p class="MsoNormal" style="margin-left: .5in; text-indent: -.25in;">&nbsp;</p>
<p class="MsoNormal"><span style="color: black;">Patches are separate into three categories &ndash; required, optional, and obsolete. Required patches are minimum patch required to have a bootable, working, and reasonable system performance. Optional patches are patches that provide extra features but not required to have a basic working system. Obsolete patches are patches that are no longer relevant.</span></p>
<p class="MsoNormal">&nbsp;</p>
<p class="MsoNormal"><a name="_Toc511918943"></a><strong><span style="font-size: 24.0pt; color: black;">Linux Kernel 4.1</span></strong><strong><span style="font-size: 24.0pt; color: black;">8 Required Patches</span></strong></p>
<p class="MsoNormal">&nbsp;</p>
<p class="MsoNormal"><a name="_emjfk4bgkgo2"></a><a name="_Toc511918945"></a><a name="_Toc517697722"></a><a name="_Toc517697721"></a><strong><span style="font-size: 18.0pt; color: black;">USB</span></strong></p>
<p class="MsoNormal">&nbsp;</p>
<p class="MsoNormal"><span style="color: black;">These patches are required to properly support USB on Ampere Altra. Without this patch set, pre-5.3 will crash on boot.</span></p>
<p class="MsoNormal">&nbsp;</p>
<table class="MsoNormalTable" style="width: 476.25pt; margin-left: 5.4pt; border-collapse: collapse; border: none;" border="1" width="635" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td style="width: 53.85pt; border: solid #ED7D31 1.0pt; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Accepted Kernel</span></p>
</td>
<td style="width: 61.55pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="82">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Hash Tag</span></p>
</td>
<td style="width: 360.85pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="481">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Subject</span></p>
</td>
</tr>
<tr>
<td style="width: 53.85pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/torvalds/linux/commit/da83a722959a82733c3ca60030cc364ca2318c5a">5.3</a></span></p>
</td>
<td style="width: 61.55pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="82">
<p class="MsoNormal"><span style="color: black;"> <a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/2daaefd921e0ece2e0b66a17590b06d6ee111d2e">2daaefd</a> </span><a name="_msoanchor_2"></a><a href="#_msocom_2"> [MM2]</a>&nbsp;</p>
</td>
<td style="width: 360.85pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="481">
<p class="MsoNormal"><span style="color: black;">BACKPORT: lib/genalloc: add gen_pool_dma_zalloc() for zeroed DMA allocations</span></p>
</td>
</tr>
<tr>
<td style="width: 53.85pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/torvalds/linux/commit/b0310c2f09bbe8aebefb97ed67949a3a7092aca6">5.3</a></span></p>
</td>
<td style="width: 61.55pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="82">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/56ae2a91acc17df4b8f72bb4a4480599cebb3710">56ae2a91</a></span></p>
</td>
<td style="width: 360.85pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="481">
<p class="MsoNormal"><span style="color: black;">BACKPORT: USB: use genalloc for USB HCs with local memory</span></p>
</td>
</tr>
<tr>
<td style="width: 53.85pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/torvalds/linux/commit/2d7a3dc3e24f43504b1f25eae8195e600f4cce8b">5.3</a></span></p>
</td>
<td style="width: 61.55pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="82">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/920eeec83032a5f9441f64a78b58f0af4dbc92a6">920eeec8</a></span></p>
</td>
<td style="width: 360.85pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="481">
<p class="MsoNormal"><span style="color: black;">BACKPORT: USB: drop HCD_LOCAL_MEM flag</span></p>
</td>
</tr>
<tr>
<td style="width: 53.85pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/torvalds/linux/commit/dd3ecf17ba70a70d2c9ef9ba725281b84f8eef12">5.3</a></span></p>
</td>
<td style="width: 61.55pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="82">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/391bde54ca356e8955051e5cf46e36d4b2ccfdc6">391bde5</a></span></p>
</td>
<td style="width: 360.85pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="481">
<p class="MsoNormal"><span style="color: black;">BACKPORT: usb: don't create dma pools for HCDs with a localmem_pool</span></p>
</td>
</tr>
<tr>
<td style="width: 53.85pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/torvalds/linux/commit/edfbcb321faf07ca970e4191abe061deeb7d3788">5.3</a></span></p>
</td>
<td style="width: 61.55pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="82">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/cea1f46e0fa2f97e49ffc1a396ded09078735b5d">cea1f46</a></span></p>
</td>
<td style="width: 360.85pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="481">
<p class="MsoNormal"><span style="color: black;">BACKPORT: usb: add a hcd_uses_dma helper</span></p>
</td>
</tr>
</tbody>
</table>
<p class="MsoNormal">&nbsp;</p>
<p class="MsoNormal"><a name="_Toc511918952"></a><a name="_Toc517697725"></a><a name="_Toc517697724"></a><a name="_Toc517697723"></a><a name="_3301o4ortual"></a><a name="_Toc517697729"></a><strong><span style="font-size: 18.0pt; color: black;">PMU</span></strong></p>
<p class="MsoNormal">&nbsp;</p>
<p class="MsoNormal"><a name="_Hlk516660059"></a><span style="color: black;">These driver patches </span><span style="color: black;">are required to support DMC-620, CMN-600, ARM DSU, SPE PMU hardware on Ampere Altra.</span></p>
<p class="MsoNormal">&nbsp;</p>
<table class="MsoNormalTable" style="width: 512.5pt; margin-left: 5.4pt; border-collapse: collapse; border: none;" border="1" width="683" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="75">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Accepted Kernel</span></p>
</td>
<td style="width: 57.3pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="76">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Hash Tag</span></p>
</td>
<td style="width: 399.25pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="532">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Subject</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal"><span style="color: black;">&nbsp;</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">&nbsp;</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><strong><span style="color: black;"><a href="http://www.linux-arm.org/git?p=linux-rm.git;a=shortlog;h=refs/heads/cmn-dev">CMN-600</a></span></strong></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;"><a href="https://github.com/torvalds/linux/commit/c8fdbbfa981a7bc64acec234620788c97d1f6a88">5.10</a></span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/283833fd390a4e2a5be92fed9308df893655e8e2">283833f</a></span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">BACKPORT: perf: Add Arm CMN-600 DT binding</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;"><a href="https://github.com/torvalds/linux/commit/bff0380f47e3f6d37b16ea025288f52a6d74f29b">5.10</a></span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/283833fd390a4e2a5be92fed9308df893655e8e2">283833f</a></span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">BACKPORT: perf: Add Arm CMN-600 PMU driver</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;"><a href="https://github.com/torvalds/linux/commit/2b694fc92a34e8c8b774a17266656d72b8cd4429">5.10</a></span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/63fbb8b2f3ea3b39283064d9289debda521663fb">63fbb8b</a></span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">BACKPORT: perf/arm-cmn: Add ACPI support</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">N/A</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/55e935bff2c60813382404065237dc25380405ed">d872d48</a></span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">NOUPSTREAM</span><a name="_msoanchor_3"></a><a href="#_msocom_3">[MM3]</a>&nbsp;<span style="color: black;">: centos: defconfig: Add CMN-600 PMU support</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">TBD</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/19a1b3868b040d9c444719eccc6ede39e5bd0857">19a1b38</a></span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">Perf: arm-cmn: Allow irq to be shared.</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">TBD</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/c6f079fdf9de2e667f78a66a520c0cb055329e34">c6f079f</a></span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">perf: arm_cmn: improve and make it work on 2P.</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal"><span style="color: black;">&nbsp;</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">&nbsp;</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><strong><span style="color: black;">ARM SPE</span></strong></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal"><span style="color: black;">5.2</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">2f798e1</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">BACKPORT: crypto: authenc - fix parsing key with misaligned rta_len</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal"><span style="color: black;">5.2</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">88946a</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI/PPTT: Modify node flag detection to find last IDENTICAL</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal"><span style="color: black;">5.2</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">4a82e16</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI/PPTT: Add function to return ACPI 6.3 Identical tokens</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal"><span style="color: black;">5.2</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">109e804</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">BACKPORT: arm_pmu: acpi: spe: Add initial MADT/SPE probing</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal"><span style="color: black;">5.2</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">83ceadd</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">BACKPORT: perf: arm_spe: Enable ACPI/Platform automatic module loading</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal"><span style="color: black;">5.2</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">9649e43</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPICA: ACPI 6.3: PPTT add additional fields in Processor S&hellip;</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal"><span style="color: black;">5.2</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">20a3235</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPICA: ACPI 6.3: MADT: add support for statistical profili&hellip;</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">N/A</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">f0bfb65</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">NOUPSTREAM:</span><a name="_msoanchor_4"></a><a href="#_msocom_4">[MM4]</a>&nbsp;<span style="color: black;"> centos: defconfig: Add ARM SPE PMU support</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal"><span style="color: black;">&nbsp;</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">&nbsp;</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><strong><span style="color: black;">ARM DSU</span></strong></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;"><a href="https://github.com/torvalds/linux/blame/3fdd47c3b40ac48e6e6e5904cf24d12e6e073a96/drivers/perf/arm_dsu_pmu.c#L701">TBD</a></span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/c015bb2eebcb97a2dfbf656f63449807e469e342">c015bb2</a></span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">perf: arm_dsu: Allow IRQ to be shared among devices.</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;"><a href="https://github.com/torvalds/linux/commit/2b694fc92a34e8c8b774a17266656d72b8cd4429">5.10</a></span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/d5b4ea2737231d334eef3c88adb210a64a0b67ec">d5b4ea2</a></span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">perf: arm_dsu: Support DSU ACPI devices (perf: arm_dsu: Support ACPI mode.)</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">N/A</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/63fbb8b2f3ea3b39283064d9289debda521663fb">63fbb8b</a></span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">NOUPSTREAM: centos: defconfig: Enable ARM_DSU_PMU support</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal"><span style="color: black;">&nbsp;</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">&nbsp;</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><strong><span style="color: black;">ARM DMC-620</span></strong></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">TBD</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">e287be8</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">perf: Add ARM DMC-620 PMU driver.</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">TBD</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">2f21c8a</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">NOUPSTREAM: centos: defconfig: Add DMC-620 PMU support</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">TBD</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">871759d</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">perf: arm_dmc620: Update ACPI ID.</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">&nbsp;</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">&nbsp;</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><strong><span style="color: black;">ARM SMMUv3 PMU (PMCG)</span></strong></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">5.6</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">0a24ea6</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">perf/core: Add function to test for event exclusion flags.</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">5.6</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">23353f8</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">BACKPORT: perf/core: Add PERF_PMU_CAP_NO_EXCLUDE for exclusion incapable PMUs.</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">5.6</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">90314cd</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI/IORT: Add support for PMCG.</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">5.6</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">1fa69b2</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">BACKPORT: perf/smmuv3: Add arm64 smmuv3 pmu driver.</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">5.6</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">6f3efbe</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">BACKPORT: perf/smmuv3: Add MSI irq support.</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">5.6</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">236a28b</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">BACKPORT: perf/smmuv3: Validate group size.</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">5.6</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">9482e6e</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">BACKPORT: perf/smmuv3: Validate groups for global filtering.</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">5.6</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">43046fc</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">BACKPORT: perf/smmuv3: Remove the leftover put_cpu() in error path In&hellip;</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">Accepted</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">1164351</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">Allow sharing MMIO registers with the SMMU driver.</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">Accepted</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">4964038</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">ACPI/IORT: Fix PMCG node always look for a single ID mapping.</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;"><span style="color: black;">TBD</span></p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">283833f</span></p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal"><span style="color: black;">NOUPSTREAM: perf: arm_cmn: add new code drop off from ARM.</span></p>
</td>
</tr>
<tr>
<td style="width: 55.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal" style="line-height: 106%;">TBD</p>
</td>
<td style="width: 57.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal">cb4b1ac</p>
</td>
<td style="width: 399.25pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="532">
<p class="MsoNormal">NOUPSTREAM: centos: defconfig: Enable ARM_SMMU_V3_PMU config</p>
</td>
</tr>
</tbody>
</table>
<p class="MsoNormal"><a name="_Toc517697732"></a><a name="_Toc511918954"></a><strong><span style="font-size: 18.0pt; color: black;">&nbsp;</span></strong></p>
<p class="MsoNormal"><strong><span style="font-size: 18.0pt; color: black;">NUMA</span></strong></p>
<p class="MsoNormal">&nbsp;</p>
<p class="MsoNormal"><span style="color: black;">These patches are required to support Ampere Altra SoC. These patches provide optimization for Ampere processors.</span></p>
<p class="MsoNormal">&nbsp;</p>
<table class="MsoNormalTable" style="width: 485.25pt; margin-left: 5.4pt; border-collapse: collapse; border: none;" border="1" width="647" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td style="width: 53.95pt; border: solid #ED7D31 1.0pt; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Accepted Kernel</span></p>
</td>
<td style="width: 55.75pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="74">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Hash Tag</span></p>
</td>
<td style="width: 375.55pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="501">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Subject</span></p>
</td>
</tr>
<tr>
<td style="width: 53.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal" style="line-height: 106%;">5.8 or see below</p>
</td>
<td style="width: 55.75pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="74">
<p class="MsoNormal"><span style="color: black;">N/A</span></p>
</td>
<td style="width: 375.55pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="501">
<p class="MsoNormal"><span style="color: black;"><a href="https://lore.kernel.org/linux-mm/20200429121126.17989-1-rppt@kernel.org/#r">[PATCH v2 00/20] mm: rework free_area_init*() funcitons</a></span></p>
</td>
</tr>
<tr>
<td style="width: 53.95pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal" style="line-height: 106%;">N/A</p>
</td>
<td style="width: 55.75pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="74">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/9db4e45b79718f96d1541b9bb2b822aa70b72cdd">9db4e45</a></span></p>
</td>
<td style="width: 375.55pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="501">
<p class="MsoNormal"><span style="color: black;">NOUPSTREAM: arm64: Kconfig: Enable NODES_SPAN_OTHER_NODES config for NUMA</span></p>
</td>
</tr>
</tbody>
</table>
<p class="MsoNormal"><a name="_Toc517697732"></a><a name="_Toc511918954"></a><strong><span style="font-size: 18.0pt; color: black;">&nbsp;</span></strong></p>
<p class="MsoNormal"><strong><span style="font-size: 18.0pt; color: black;">COMPILER</span></strong></p>
<p class="MsoNormal"><span style="color: black;">&nbsp;</span></p>
<p class="MsoNormal"><span style="color: black;">These patches are required for compilation with the Ampere Ampere compiler (based on GCC: </span><a href="https://www.gnu.org/software/gcc/"><span class="internetlink"><span style="color: blue;">https://www.gnu.org/software/gcc/</span></span></a><span style="color: black;"> ): </span><a href="https://developer.amperecomputing.com/resources/"><span style="color: blue;">https://developer.amperecomputing.com/resources/</span></a><span style="color: black;"> .</span></p>
<p class="MsoNormal">&nbsp;</p>
<table class="MsoNormalTable" style="width: 489.75pt; margin-left: 5.15pt; border-collapse: collapse; border: none;" border="1" width="653" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td style="width: .75in; border: solid #ED7D31 1.0pt; background: #F79646; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Accepted Kernel</span></p>
</td>
<td style="width: 55.2pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="74">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Hash Tag</span></p>
</td>
<td style="width: 380.55pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="507">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Subject</span></p>
</td>
</tr>
<tr>
<td style="width: .75in; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">N/A</p>
</td>
<td style="width: 55.2pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="74">
<p class="MsoNormal"><span style="color: black;">686c6da</span></p>
</td>
<td style="width: 380.55pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="507">
<p class="MsoNormal"><span style="color: black;">NOUPSTREAM: Workaround APM gcc issue with loop-optimization when building perf</span></p>
</td>
</tr>
<tr>
<td style="width: .75in; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">N/A</p>
</td>
<td style="width: 55.2pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="74">
<p class="MsoNormal"><span style="color: black;">8afb6a8</span></p>
</td>
<td style="width: 380.55pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="507">
<p class="MsoNormal"><span style="color: black;">NOUPSTREAM: scripts: Fix compilation error when using Ampere native toolchain</span></p>
</td>
</tr>
<tr>
<td style="width: .75in; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">N/A</p>
</td>
<td style="width: 55.2pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="74">
<p class="MsoNormal"><span style="color: black;">f9311e4</span></p>
</td>
<td style="width: 380.55pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="507">
<p class="MsoNormal"><span style="color: black;">NOUPSTREAM: scripts: Fix compilation error when using Ampere native toolchain</span></p>
</td>
</tr>
<tr>
<td style="width: .75in; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">N/A</p>
</td>
<td style="width: 55.2pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="74">
<p class="MsoNormal"><span style="color: black;">c116c82</span></p>
</td>
<td style="width: 380.55pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="507">
<p class="MsoNormal"><span style="color: black;">NOUPSTREAM: Workaround Ampere gcc issue with loop-optimization when building perf</span></p>
</td>
</tr>
</tbody>
</table>
<p class="MsoNormal"><a name="_Toc517697733"></a><strong><span style="font-size: 18.0pt; color: black;">&nbsp;</span></strong></p>
<p class="MsoNormal"><strong><span style="font-size: 18.0pt; color: black;">ARM64</span></strong></p>
<p class="MsoNormal"><span style="color: black;">&nbsp;</span></p>
<p class="MsoNormal"><span style="color: black;">&nbsp;This patch is required to fix kernel crash.</span></p>
<p class="MsoNormal">&nbsp;</p>
<table class="MsoNormalTable" style="width: 489.75pt; margin-left: 5.4pt; border-collapse: collapse; border: none;" border="1" width="653" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td style="width: .75in; border: solid #ED7D31 1.0pt; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Accepted Kernel</span></p>
</td>
<td style="width: 55.7pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="74">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Hash Tag</span></p>
</td>
<td style="width: 380.05pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="507">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Subject</span></p>
</td>
</tr>
<tr>
<td style="width: .75in; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal"><a href="https://github.com/torvalds/linux/commit/582a32e708823e5957fd73ccd78dc4a9e49d21ea">5.0</a></p>
</td>
<td style="width: 55.7pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="74">
<p class="MsoNormal"><span style="color: black;"><a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/5db43ffae56bb06283280ddac8d3f9bbe939d2de">5db43ff</a></span></p>
</td>
<td style="width: 380.05pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="507">
<p class="MsoNormal"><span style="color: black;">BACKPORT: efi/arm: Revert "Defer persistent reservations until after paging_init()"</span></p>
</td>
</tr>
</tbody>
</table>
<p class="MsoNormal"><span style="color: black;">&nbsp;</span></p>
<p class="MsoNormal"><span style="color: black;">These patches are required to add vulnerability features in sysfs.</span></p>
<p class="MsoNormal">&nbsp;</p>
<table class="MsoNormalTable" style="width: 489.75pt; margin-left: 5.15pt; border-collapse: collapse; border: none;" border="1" width="653" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; background: #F79646; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Accepted Kernel</span></p>
</td>
<td style="width: 56.55pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Hash Tag</span></p>
</td>
<td style="width: 379.3pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="506">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Subject</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.3</p>
</td>
<td style="width: 56.55pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal"><span style="color: black;">b6f5d5c</span></p>
</td>
<td style="width: 379.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="506">
<p class="MsoNormal"><span style="color: black;">BACKPORT: arm64: add sysfs vulnerability show for meltdown</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.3</p>
</td>
<td style="width: 56.55pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal"><span style="color: black;">be1dbd0</span></p>
</td>
<td style="width: 379.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="506">
<p class="MsoNormal"><span style="color: black;">BACKPORT: arm64: Add sysfs vulnerability show for spectre-v1</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">N/A</p>
</td>
<td style="width: 56.55pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="75">
<p class="MsoNormal"><span style="color: black;">9d345e4</span></p>
</td>
<td style="width: 379.3pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="506">
<p class="MsoNormal"><span style="color: black;">NOUPSTREAM: VARIANT 2: arm64: add vulnerability show for retpoline spectre-v2</span><a name="_msoanchor_5"></a><a href="#_msocom_5">[MM5]</a>&nbsp;</p>
</td>
</tr>
</tbody>
</table>
<p class="MsoNormal"><strong><span style="font-size: 18.0pt; color: black;">&nbsp;</span></strong></p>
<p class="MsoNormal"><span style="color: black;">This patch is required to fix PCI ECAM reading for Altra SOC.</span></p>
<p class="MsoNormal">&nbsp;</p>
<table class="MsoNormalTable" style="width: 489.75pt; margin-left: 5.4pt; border-collapse: collapse; border: none;" border="1" width="653" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td style="width: .75in; border: solid #ED7D31 1.0pt; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Accepted Kernel</span></p>
</td>
<td style="width: 55.7pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="74">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Hash Tag</span></p>
</td>
<td style="width: 380.05pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="507">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Subject</span></p>
</td>
</tr>
<tr>
<td style="width: .75in; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal">TBD</p>
</td>
<td style="width: 55.7pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="74">
<p class="MsoNormal"><span style="color: black;"> <a > </a><a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/0d8dd94ec5d2d4aee8a955763ed93a49187b6c77">0d8dd94</a></span></p>
</td>
<td style="width: 380.05pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="507">
<p class="MsoNormal"><span style="color: black;">drivers/pci: Add ecam quirk for Ampere Altra SOC.</span></p>
</td>
</tr>
</tbody>
</table>
<p class="MsoNormal"><strong><span style="font-size: 18.0pt; color: black;">&nbsp;</span></strong></p>
<p class="MsoNormal"><span style="color: black;">This patch is required to fix soft lockup during heavy stress test .</span></p>
<p class="MsoNormal">&nbsp;</p>
<table class="MsoNormalTable" style="width: 489.75pt; margin-left: 5.4pt; border-collapse: collapse; border: none;" border="1" width="653" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td style="width: .75in; border: solid #ED7D31 1.0pt; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Accepted Kernel</span></p>
</td>
<td style="width: 55.7pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="74">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Hash Tag</span></p>
</td>
<td style="width: 380.05pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="507">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Subject</span></p>
</td>
</tr>
<tr>
<td style="width: .75in; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal">5.8</p>
</td>
<td style="width: 55.7pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="74">
<p class="MsoNormal">d6f5dfc</p>
</td>
<td style="width: 380.05pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="507">
<p class="MsoNormal">BACKPORT: Split the old READ_IMPLIES_EXEC workaround from executable.</p>
</td>
</tr>
</tbody>
</table>
<p class="MsoNormal"><strong><span style="font-size: 18.0pt; color: black;">&nbsp;</span></strong></p>
<p class="MsoNormal"><strong><span style="font-size: 18.0pt; color: black;">Crypto</span></strong><a name="_msoanchor_6"></a><a href="#_msocom_6">[MM6]</a>&nbsp;</p>
<p class="MsoNormal"><span style="color: black;">&nbsp;</span></p>
<p class="MsoNormal"><span style="color: black;">These patches are required to fix kernel crashes during LTP testing.</span></p>
<p class="MsoNormal">&nbsp;</p>
<table class="MsoNormalTable" style="width: 489.75pt; margin-left: 5.4pt; border-collapse: collapse; border: none;" border="1" width="653" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Accepted Kernel</span></p>
</td>
<td style="width: 56.5pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="75">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Hash Tag</span></p>
</td>
<td style="width: 379.35pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="506">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Subject</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal">5.0</p>
</td>
<td style="width: 56.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="75">
<p class="MsoNormal"><span style="color: black;">2f798e1</span></p>
</td>
<td style="width: 379.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="506">
<p class="MsoNormal"><span style="color: black;">BACKPORT: crypto: authenc - fix parsing key with misaligned rta_len</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="72">
<p class="MsoNormal">5.4</p>
</td>
<td style="width: 56.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="75">
<p class="MsoNormal"><span style="color: black;">a9b2432</span></p>
</td>
<td style="width: 379.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 4.9pt;" valign="top" width="506">
<p class="MsoNormal"><span style="color: black;">BACKPORT: crypto: user - prevent operating on larval algorithms</span></p>
</td>
</tr>
</tbody>
</table>
<p class="MsoNormal"><strong><span style="font-size: 18.0pt; color: black;">&nbsp;</span></strong></p>
<p class="MsoNormal"><strong><span style="font-size: 18.0pt; color: black;">APEI</span></strong></p>
<p class="MsoNormal">&nbsp;</p>
<p class="MsoNormal"><span style="color: black;">&nbsp;These patches are required to support APEI/RAS features for Ampere Altra.</span></p>
<p class="MsoNormal">&nbsp;</p>
<table class="MsoNormalTable" style="width: 489.75pt; margin-left: 5.15pt; border-collapse: collapse; border: none;" border="1" width="653" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; background: #F79646; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Accepted Kernel</span></p>
</td>
<td style="width: 57.35pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Hash Tag</span></p>
</td>
<td style="width: 378.5pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Subject</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">d2e5e81</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Don't wait to serialise with oops messages when panic()ing</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">460f959</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Remove silent flag from ghes_read_estatus()</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">a33b383</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Switch estatus pool to use vmalloc memory</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">9778f65</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Make hest.c manage the estatus memory pool</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">2888525</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Make estatus pool allocation a static size</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">9ae38f2</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Don't store CPER records physical address in struct ghes</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">ab202ee</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Remove spurious GHES_TO_CLEAR check</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">f36998d</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Don't update struct ghes' flags in read/clear estatus</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">fb2bfdc</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Generalise the estatus queue's notify code</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">6c070ab</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Don't allow ghes_ack_error() to mask earlier errors</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">2dae32f</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Move NOTIFY_SEA between the estatus-queue and NOTIFY_NMI</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">7e0c9ae</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Switch NOTIFY_SEA to use the estatus queue</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">f78e808</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: KVM: arm/arm64: Add kvm_ras.h to collect kvm specific RAS plumbing</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">ab77d4b</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: arm64: KVM/mm: Move SEA handling behind a single 'claim' interface</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">2ff3da1</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Move locking to the notification helper</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">71b03af</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Let the notification helper specify the fixmap slot</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">15304bd</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Pass ghes and estatus separately to avoid a later copy</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">4c66fd1</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Make GHES estatus header validation more user friendly</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">a90df19</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Split ghes_read_estatus() to allow a peek at the CPER length</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">de8192e</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Only use queued estatus entry during in_nmi_queue_one_entry()</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">073712f</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Use separate fixmap pages for arm64 NMI-like notifications</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">f845034</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: mm/memory-failure: Add memory_failure_queue_kick()</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">ac5d13a</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Kick the memory_failure() queue for synchronous err</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">76f72cb</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: arm64: acpi: Make apei_claim_sea() synchronise with APEI's irq work</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">535e7eb</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: firmware: arm_sdei: Add ACPI GHES registration helper</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">5.1</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="color: black;">e2b0f47</span></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="color: black;">BACKPORT: ACPI / APEI: Add support for the SDEI GHES Notification type</span></p>
</td>
</tr>
</tbody>
</table>
<p class="MsoNormal"><span style="color: black;">&nbsp;</span></p>
<p class="MsoNormal">&nbsp;</p>
<p class="MsoNormal"><strong><span style="font-size: 18.0pt; color: black;">HW Monitor</span></strong></p>
<p class="MsoNormal">&nbsp;</p>
<p class="MsoNormal"><span style="color: black;">&nbsp;These patches are required to support HW monitor for Ampere Altra.</span></p>
<p class="MsoNormal">&nbsp;</p>
<table class="MsoNormalTable" style="width: 489.75pt; margin-left: 5.15pt; border-collapse: collapse; border: none;" border="1" width="653" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; background: #F79646; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Accepted Kernel</span></p>
</td>
<td style="width: 57.35pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Hash Tag</span></p>
</td>
<td style="width: 378.5pt; border: solid #ED7D31 1.0pt; border-left: none; background: #F79646; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal"><span style="font-size: 10.0pt; color: black;">Subject</span></p>
</td>
</tr>
<tr>
<td style="width: 53.9pt; border: solid #ED7D31 1.0pt; border-top: none; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="72">
<p class="MsoNormal">TBD</p>
</td>
<td style="width: 57.35pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="76">
<p class="MsoNormal"><a href="https://github.com/AmpereComputing/ampere-centos-kernel/commit/f2e6dee522cc4be9dd094c30dc88273f44d5ffe2">f2e6dee</a></p>
</td>
<td style="width: 378.5pt; border-top: none; border-left: none; border-bottom: solid #ED7D31 1.0pt; border-right: solid #ED7D31 1.0pt; padding: 0in 5.4pt 0in 5.15pt;" valign="top" width="505">
<p class="MsoNormal">hwmon: Add Ampere Altra HW monitor driver</p>
</td>
</tr>
</tbody>
</table>
<p class="MsoNormal"><span style="color: black;">&nbsp;</span></p>
<p class="MsoNormal">&nbsp;</p>
<p class="MsoNormal">&nbsp;</p>
</div>
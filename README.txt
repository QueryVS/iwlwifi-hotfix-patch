

>> This is not an upstream-approved root-cause fix. It is a local workaround that avoids the failing GL D3 suspend/resume paths and has been observed to restore reliable s2idle resume on the affected BE200 system.


wifi: iwlwifi: avoid GL D3 suspend on s2idle

Work around BE200/GL resume failures by skipping WoWLAN/no-WoWLAN D3
suspend paths and disabling PCI D3cold for GL devices. Affected systems
can otherwise resume with firmware asserts, reset ACK timeouts, and MMIO
reads returning 0xffffffff.

Link: https://bugzilla.kernel.org/show_bug.cgi?id=221695



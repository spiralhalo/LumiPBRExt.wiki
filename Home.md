Welcome to the LumiPBRExt wiki!

# News

## 2020-24-12

Starting from Lumi Lights v0.7, the `LUMI_PBR` directive will be deprecated and replaced with `LUMI_PBRX`. This is due to mishandling of respackopts integration causing `LUMI_PBR` definition to be controlled by respackopts regardless of whether Lumi Lights is present or not.

**If you're making a resource pack with the `LUMI_PBRX` directive, please state your resourcepack to require Lumi Lights v0.7 and (optionally) Lumi PBR Ext v0.5**

Using `LUMI_PBR` directive will still work, but it will break rendering if the user has respackopts but Lumi Lights is unloaded. This is a rare scenario, so you ought to weight the tradeoff between supporting old versions of Lumi Lights vs supporting respackopts without breaking and choose which approach to pick.
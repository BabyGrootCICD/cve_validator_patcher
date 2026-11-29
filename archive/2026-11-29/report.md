# Vulnerability intel — 2026-11-29

Window: `2026-11-28 08:12` → `2026-11-29 08:12` (UTC)

## Summary

| Metric | Value |
|---|---|
| Advisories collected (deduplicated) | 106 |
| Critical | 19 |
| With public exploit / PoC | 22 |
| Repositories scanned | 291 |
| Dependencies checked | 81158 |
| Findings discovered today | 0 |
| …of which from today's advisories | 0 |
| Still unresolved | 0 |

## Sources

| Source | Status | Records |
|---|---|---|
| CVE (NVD) | ok | 80 |
| OSV | ok | 2 |
| ENISA EUVD | ok | 80 |
| GitHub Advisory Database | ok | 76 |
| OpenSSF Malicious Packages | ok | 2 |
| Vulners | skipped: VULNERS_API_KEY not set | – |
| AttackerKB | skipped: ATTACKERKB_API_KEY not set | – |
| Sploitus | ok | 38 |
| OWASP Top 10 (CWE mapping) | ok | 71 |

## Exposure in my repositories

No vulnerable dependencies newly discovered today.

## Exploits / PoCs published

| Advisory | Aliases | Exploit refs |
|---|---|---|
| [CVE-2026-138005](https://nvd.nist.gov/vuln/detail/CVE-2026-138005) | EUVD-2026-137575, GHSA-2vqf-x4r6-jffc, SPLOITUS-9856BE48-B07… | https://github.com/Yxuan18/vul |
| [SPLOITUS-0978C08C-722D-535C-96A3-FBF10202744B](https://sploitus.com/exploit?id=0978C08C-722D-535C-96A3-FBF10202744B) | CVE-2026-48907, SPLOITUS-24AD2EE4-C8D6-52BB-8A59-5B15701A0B9… | https://github.com/aramosf/poc-cve-2026-48907 |
| [SPLOITUS-16F8023F-8473-561E-8EBB-27A03338F328](https://sploitus.com/exploit?id=16F8023F-8473-561E-8EBB-27A03338F328) | CVE-2026-125812, SPLOITUS-4564C8A2-0287-5435-A654-FFDF6F8F40… | https://github.com/dinosn/cve-2026-125812-poc<br>https://github.com/foxcornlab/wp-rocket-scanner |
| [SPLOITUS-2801A93C-C7FF-54B4-8D3C-E5E5B641F071](https://sploitus.com/exploit?id=2801A93C-C7FF-54B4-8D3C-E5E5B641F071) | CVE-2022-42889 | https://github.com/Zhaoyi-Fan/text4shell-request-poc |
| [SPLOITUS-54ED2276-AB65-506F-AD35-550E4F0C2F82](https://sploitus.com/exploit?id=54ED2276-AB65-506F-AD35-550E4F0C2F82) | CVE-2026-99362, SPLOITUS-60F55CCD-D385-5FDB-A4A7-8F0464BDDCC… | https://github.com/Quaerendir/cve-2026-99362-audit<br>https://github.com/al00000000al/nfs2root_demo |
| [SPLOITUS-5C804805-373A-5E50-9FBD-40CB39EDCE16](https://sploitus.com/exploit?id=5C804805-373A-5E50-9FBD-40CB39EDCE16) | CVE-2026-111497, CVE-2026-112477, SPLOITUS-8FD9A9EF-6A62-5CF… | https://github.com/Tenrion618/brscan<br>https://github.com/misalovesjapuszko/melaton1ne |
| [SPLOITUS-E7C77F5C-3886-548C-B9EF-2165401DFAEF](https://sploitus.com/exploit?id=E7C77F5C-3886-548C-B9EF-2165401DFAEF) | CVE-2026-126259 | https://github.com/mein-0/FortiMeow |
| [SPLOITUS-46DF92B1-9060-5088-A65F-49E406E09E1D](https://sploitus.com/exploit?id=46DF92B1-9060-5088-A65F-49E406E09E1D) | CVE-2026-133336, SPLOITUS-4C5525EE-1EFF-5D3C-9D13-1A215247E0… | https://github.com/Rayaauy/CVE-2026-133336 |
| [SPLOITUS-07D759E2-9728-5004-B93E-8046D3D25CA2](https://sploitus.com/exploit?id=07D759E2-9728-5004-B93E-8046D3D25CA2) | CVE-2026-129496, SPLOITUS-2621E9E2-E8BA-587A-833C-23CC0C74F0… | https://github.com/trustrgb/cve-2026-129496-poc |
| [SPLOITUS-395C9A3D-5514-5038-9A27-AF4EFE6CF346](https://sploitus.com/exploit?id=395C9A3D-5514-5038-9A27-AF4EFE6CF346) | CVE-2026-133250, SPLOITUS-B1C8E3E8-00A1-5352-B334-B5A56E3FB4… | https://github.com/googlesky/CVE-2026-133250 |
| [SPLOITUS-93FAB99F-E216-543B-8A2D-095B72DF116A](https://sploitus.com/exploit?id=93FAB99F-E216-543B-8A2D-095B72DF116A) | CVE-2025-14174, CVE-2025-31277, CVE-2025-43529 | https://github.com/bromhobit/WebKitShield-RootHide |
| [SPLOITUS-D4A268DD-A95A-550D-999C-7A6D4EB74510](https://sploitus.com/exploit?id=D4A268DD-A95A-550D-999C-7A6D4EB74510) | CVE-2026-18322 | https://github.com/im0xfay/CVE-2026-18322 |
| [SPLOITUS-A34938CB-EDA1-5781-AF65-676EDE19E450](https://sploitus.com/exploit?id=A34938CB-EDA1-5781-AF65-676EDE19E450) | CVE-2026-137907, SPLOITUS-E7C99D48-5BDA-5DAF-9EEC-E313E9B2C0… | https://github.com/googlesky/CVE-2026-137907 |
| [SPLOITUS-4CF1E396-B2D8-5EF8-9F5A-5C6CCF066DB7](https://sploitus.com/exploit?id=4CF1E396-B2D8-5EF8-9F5A-5C6CCF066DB7) | CVE-2025-5273, CVE-2025-54073, CVE-2026-54549 | https://github.com/promptlabth/birdguard-benchmark |
| [SPLOITUS-A9C806DD-A8E0-55FC-904B-DD67C37829DF](https://sploitus.com/exploit?id=A9C806DD-A8E0-55FC-904B-DD67C37829DF) | CVE-2024-35233, CVE-2025-53607, CVE-2026-120701, CVE-2026-12… | https://github.com/foxcornlab/geoserver-scanner |
| [SPLOITUS-3FE9AC7E-8174-5164-8EB8-A2659E6A454E](https://sploitus.com/exploit?id=3FE9AC7E-8174-5164-8EB8-A2659E6A454E) | CVE-2026-31431 | https://github.com/momokii/shirudo-poc |
| [SPLOITUS-55DAD67C-BC59-55DC-A240-0B94B10F7FDB](https://sploitus.com/exploit?id=55DAD67C-BC59-55DC-A240-0B94B10F7FDB) | CVE-2026-99233, SPLOITUS-E2F17BAF-253C-5612-92A9-63FBCBD61C7… | https://github.com/Aoki-Shinshi/CVE-2026-99233 |
| [SPLOITUS-AEC3E249-21A3-5119-96C2-E65721089A48](https://sploitus.com/exploit?id=AEC3E249-21A3-5119-96C2-E65721089A48) | CVE-2026-43499 | https://github.com/qwe28256/IonStack-HW |
| [SPLOITUS-C1E0BA45-1658-57CE-84DE-E30E729AF1A5](https://sploitus.com/exploit?id=C1E0BA45-1658-57CE-84DE-E30E729AF1A5) | CVE-2026-98260 | https://github.com/Huang22333/ghostroot |
| [SPLOITUS-3A746D26-A1ED-50A0-A931-0B454A34303C](https://sploitus.com/exploit?id=3A746D26-A1ED-50A0-A931-0B454A34303C) | CVE-2026-99491 | https://github.com/jing032-ai/pd2505-oneroot |
| [SPLOITUS-5A46B221-0A09-58EC-8296-E3B0B878B624](https://sploitus.com/exploit?id=5A46B221-0A09-58EC-8296-E3B0B878B624) | CVE-2026-53361, SPLOITUS-88A17773-168D-53E8-B800-83DB8111CEF… | https://github.com/Aoki-Shinshi/CVE-2026-53361 |
| [SPLOITUS-1A6DF262-D85B-596E-8995-9A22C9CDA3D4](https://sploitus.com/exploit?id=1A6DF262-D85B-596E-8995-9A22C9CDA3D4) | CVE-2026-99489 | https://github.com/Aoki-Shinshi/CVE-2026-99489 |

## OWASP Top 10 breakdown

| Category | Advisories |
|---|---|
| A01:2025 Broken Access Control | 19 |
| A03:2025 Software Supply Chain Failures | 2 |
| A04:2025 Cryptographic Failures | 8 |
| A05:2025 Injection | 22 |
| A06:2025 Insecure Design | 5 |
| A07:2025 Authentication Failures | 10 |
| A10:2025 Mishandling of Exceptional Conditions | 10 |

## All advisories

| ID | Severity | Sources | Packages | Title |
|---|---|---|---|---|
| [CVE-2026-138005](https://nvd.nist.gov/vuln/detail/CVE-2026-138005) | CRITICAL | CVE (NVD), ENISA EUVD, GitHub Advisory Database, Sploitus |  | A vulnerability was detected in TRENDnet TEW-751DR 1.03B01. Affected by this vulnerability is the function gena.php::GENA_notify_init of the… |
| [CVE-2026-138082](https://nvd.nist.gov/vuln/detail/CVE-2026-138082) | CRITICAL | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability has been found in Tenda AC10U 15.03.06.48_multi_TDE01. This vulnerability affects the function ate_ifconfig_set of the file … |
| [CVE-2026-138090](https://nvd.nist.gov/vuln/detail/CVE-2026-138090) | CRITICAL | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was determined in Tenda AC10U 15.03.06.48. Affected by this issue is the function ate_ifconfig_set of the file /bin/httpd of… |
| [CVE-2026-138091](https://nvd.nist.gov/vuln/detail/CVE-2026-138091) | CRITICAL | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was identified in Tenda AC10U 15.03.06.48. This affects the function TendaTelnet of the file /goform/telnet of the component… |
| [CVE-2026-138165](https://nvd.nist.gov/vuln/detail/CVE-2026-138165) | CRITICAL | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A flaw has been found in D-Link R15 up to 1.22. Affected is an unknown function of the file /flupl/nodered of the component Upload Handler. … |
| [SPLOITUS-0978C08C-722D-535C-96A3-FBF10202744B](https://sploitus.com/exploit?id=0978C08C-722D-535C-96A3-FBF10202744B) | CRITICAL | Sploitus |  | Exploit for Improper Access Control in Widgetfactorylimited Jce |
| [CVE-2026-138102](https://nvd.nist.gov/vuln/detail/CVE-2026-138102) | HIGH | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A security vulnerability has been detected in D-Link DIR-620S 4.0.2. This vulnerability affects unknown code of the file /usr/sbin/anweb of … |
| [CVE-2026-138199](https://nvd.nist.gov/vuln/detail/CVE-2026-138199) | HIGH | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was found in D-Link DIR-629 1.03.B01 CN. This affects the function dhcps4start of the file /etc/services/DHCPS/dhcpserver.ph… |
| [SPLOITUS-16F8023F-8473-561E-8EBB-27A03338F328](https://sploitus.com/exploit?id=16F8023F-8473-561E-8EBB-27A03338F328) | CRITICAL | Sploitus |  | Exploit for CVE-2026-125812 |
| [SPLOITUS-2801A93C-C7FF-54B4-8D3C-E5E5B641F071](https://sploitus.com/exploit?id=2801A93C-C7FF-54B4-8D3C-E5E5B641F071) | CRITICAL | Sploitus |  | Exploit for Code Injection in Apache Commons_Text |
| [SPLOITUS-54ED2276-AB65-506F-AD35-550E4F0C2F82](https://sploitus.com/exploit?id=54ED2276-AB65-506F-AD35-550E4F0C2F82) | CRITICAL | Sploitus |  | Exploit for CVE-2026-99362 |
| [SPLOITUS-5C804805-373A-5E50-9FBD-40CB39EDCE16](https://sploitus.com/exploit?id=5C804805-373A-5E50-9FBD-40CB39EDCE16) | CRITICAL | Sploitus |  | Exploit for Unchecked Return Value in Google Brotli |
| [SPLOITUS-E7C77F5C-3886-548C-B9EF-2165401DFAEF](https://sploitus.com/exploit?id=E7C77F5C-3886-548C-B9EF-2165401DFAEF) | CRITICAL | Sploitus |  | FortiMeow |
| [SPLOITUS-46DF92B1-9060-5088-A65F-49E406E09E1D](https://sploitus.com/exploit?id=46DF92B1-9060-5088-A65F-49E406E09E1D) | CRITICAL | Sploitus |  | Exploit for CVE-2026-133336 |
| [CVE-2026-138201](https://nvd.nist.gov/vuln/detail/CVE-2026-138201) | CRITICAL | CVE (NVD), ENISA EUVD |  | A vulnerability was identified in D-Link DIR-629 1.03.B01_CN. Affected is an unknown function of the file /etc/services/DEVICE.TIME.php of t… |
| [SPLOITUS-07D759E2-9728-5004-B93E-8046D3D25CA2](https://sploitus.com/exploit?id=07D759E2-9728-5004-B93E-8046D3D25CA2) | CRITICAL | Sploitus |  | Exploit for CVE-2026-129496 |
| [SPLOITUS-395C9A3D-5514-5038-9A27-AF4EFE6CF346](https://sploitus.com/exploit?id=395C9A3D-5514-5038-9A27-AF4EFE6CF346) | CRITICAL | Sploitus |  | Exploit for CVE-2026-133250 |
| [SPLOITUS-93FAB99F-E216-543B-8A2D-095B72DF116A](https://sploitus.com/exploit?id=93FAB99F-E216-543B-8A2D-095B72DF116A) | HIGH | Sploitus |  | Exploit for Improper Restriction of Operations within the Bounds of a Memory Buffer in Google Chrome |
| [SPLOITUS-D4A268DD-A95A-550D-999C-7A6D4EB74510](https://sploitus.com/exploit?id=D4A268DD-A95A-550D-999C-7A6D4EB74510) | HIGH | Sploitus |  | Exploit for CVE-2026-18322 |
| [CVE-2026-138099](https://nvd.nist.gov/vuln/detail/CVE-2026-138099) | HIGH | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was identified in Tenda AC10U 1.18.6. Affected by this vulnerability is the function readUsb of the component ATE Service. S… |
| [CVE-2026-138294](https://nvd.nist.gov/vuln/detail/CVE-2026-138294) | HIGH | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | GPAC before 26.07.0 contains a path traversal vulnerability in the httpout filter that allows unauthenticated remote attackers to read files… |
| [CVE-2026-138346](https://nvd.nist.gov/vuln/detail/CVE-2026-138346) | HIGH | CVE (NVD), ENISA EUVD |  | In Y Soft SAFEQ Cloud PC Client for Windows and macOS before 2026.09.03.4, under specific conditions, an attacker who already has access to … |
| [SPLOITUS-A34938CB-EDA1-5781-AF65-676EDE19E450](https://sploitus.com/exploit?id=A34938CB-EDA1-5781-AF65-676EDE19E450) | HIGH | Sploitus |  | Exploit for Out-of-bounds Write in Ffmpeg |
| [CVE-2026-138256](https://nvd.nist.gov/vuln/detail/CVE-2026-138256) | HIGH | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | Apprise before 1.12.0 contains an improper certificate validation vulnerability in NotifyEmail.send that ignores verify_certificate for SMTP… |
| [CVE-2026-138293](https://nvd.nist.gov/vuln/detail/CVE-2026-138293) | HIGH | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | emailjs 3.2.0 before 5.0.4 contains an address parsing vulnerability in addressparser that allows attackers to inject hidden recipients by a… |
| [SPLOITUS-4CF1E396-B2D8-5EF8-9F5A-5C6CCF066DB7](https://sploitus.com/exploit?id=4CF1E396-B2D8-5EF8-9F5A-5C6CCF066DB7) | HIGH | Sploitus |  | birdguard-benchmark |
| [SPLOITUS-A9C806DD-A8E0-55FC-904B-DD67C37829DF](https://sploitus.com/exploit?id=A9C806DD-A8E0-55FC-904B-DD67C37829DF) | HIGH | Sploitus |  | Exploit for CVE-2026-129245 |
| [SPLOITUS-3FE9AC7E-8174-5164-8EB8-A2659E6A454E](https://sploitus.com/exploit?id=3FE9AC7E-8174-5164-8EB8-A2659E6A454E) | HIGH | Sploitus |  | Exploit for Improper Validation of Consistency within Input in Linux Linux_Kernel |
| [SPLOITUS-55DAD67C-BC59-55DC-A240-0B94B10F7FDB](https://sploitus.com/exploit?id=55DAD67C-BC59-55DC-A240-0B94B10F7FDB) | HIGH | Sploitus |  | Exploit for CVE-2026-99233 |
| [SPLOITUS-AEC3E249-21A3-5119-96C2-E65721089A48](https://sploitus.com/exploit?id=AEC3E249-21A3-5119-96C2-E65721089A48) | HIGH | Sploitus |  | IonStack-HW |
| [SPLOITUS-C1E0BA45-1658-57CE-84DE-E30E729AF1A5](https://sploitus.com/exploit?id=C1E0BA45-1658-57CE-84DE-E30E729AF1A5) | HIGH | Sploitus |  | Exploit for CVE-2026-98260 |
| [CVE-2026-138079](https://nvd.nist.gov/vuln/detail/CVE-2026-138079) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A security vulnerability has been detected in TencentCloud Octop up to 1.0.3b7. Affected by this vulnerability is the function _workspace_io… |
| [CVE-2026-138050](https://nvd.nist.gov/vuln/detail/CVE-2026-138050) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A weakness has been identified in OpenAirInterface oai-cn5g-udr up to 2.2.2. This vulnerability affects unknown code of the file src/udr_app… |
| [CVE-2026-138055](https://nvd.nist.gov/vuln/detail/CVE-2026-138055) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was found in Cloud-CV EvalAI up to 30128ca50ab24a0c65e556d78199309e8ecc3eae. This affects an unknown function of the file se… |
| [CVE-2026-138056](https://nvd.nist.gov/vuln/detail/CVE-2026-138056) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was determined in SonicJs-Org SonicJS up to 3.0.1. This impacts the function AuthManager.verifyToken of the file packages/co… |
| [CVE-2026-138074](https://nvd.nist.gov/vuln/detail/CVE-2026-138074) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was found in go-dev-frame sponge up to 1.16.1. The affected element is an unknown function of the file pkg/jwt/option.go of … |
| [CVE-2026-138075](https://nvd.nist.gov/vuln/detail/CVE-2026-138075) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was determined in shopizer-ecommerce shopizer up to 3.2.5. The impacted element is an unknown function of the file sm-core/s… |
| [CVE-2026-138077](https://nvd.nist.gov/vuln/detail/CVE-2026-138077) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A security flaw has been discovered in uvwt agentdock up to 1.1.1. This impacts the function runtimeAPIHandler of the file internal/httpx/ru… |
| [CVE-2026-138078](https://nvd.nist.gov/vuln/detail/CVE-2026-138078) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A weakness has been identified in 0x2E fusion up to 1.3.0. Affected is an unknown function of the file backend/internal/handler/fever.go of … |
| [CVE-2026-138080](https://nvd.nist.gov/vuln/detail/CVE-2026-138080) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was detected in TencentCloud Octop up to 1.0.3b7. Affected by this issue is the function _enforce_wizard_token_phase of the … |
| [CVE-2026-138083](https://nvd.nist.gov/vuln/detail/CVE-2026-138083) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was found in 2227324689 gpmall up to c5dd5bacb052e2d4afda5ed1f7f07c17428192d5. This issue affects the function creatJwtToken… |
| [CVE-2026-138087](https://nvd.nist.gov/vuln/detail/CVE-2026-138087) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A flaw has been found in linhaojun857 aurora up to 07e9524caacf6ceb021f3408e73f900f230d05f2. This impacts the function generalKey of the fil… |
| [CVE-2026-138093](https://nvd.nist.gov/vuln/detail/CVE-2026-138093) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A weakness has been identified in alexander-torosh yona-cms up to 0.5.0. This issue affects the function loginAction of the file app/modules… |
| [CVE-2026-138096](https://nvd.nist.gov/vuln/detail/CVE-2026-138096) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability has been found in weison-tech yii2-cms up to 1.0.2. This affects an unknown function of the file protected/core/config/web.p… |
| [CVE-2026-138097](https://nvd.nist.gov/vuln/detail/CVE-2026-138097) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was found in weison-tech yii2-cms up to 1.0.2. This impacts the function isActive of the file AccessControl.php of the compo… |
| [CVE-2026-138098](https://nvd.nist.gov/vuln/detail/CVE-2026-138098) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was determined in weison-tech yii2-cms up to 1.0.2. Affected is an unknown function of the file protected/core/config/common… |
| [CVE-2026-138100](https://nvd.nist.gov/vuln/detail/CVE-2026-138100) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A security flaw has been discovered in MassGen up to 0.1.97. Affected by this issue is the function __init__ of the file massgen/filesystem_… |
| [CVE-2026-138103](https://nvd.nist.gov/vuln/detail/CVE-2026-138103) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was detected in ssssssss-team magic-api up to 2.2.2. This issue affects the function saveFile of the file MagicResourceContr… |
| [CVE-2026-138105](https://nvd.nist.gov/vuln/detail/CVE-2026-138105) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability has been found in ssssssss-team magic-api 2.2.2. The affected element is an unknown function of the file /magic/web/datasour… |
| [CVE-2026-138109](https://nvd.nist.gov/vuln/detail/CVE-2026-138109) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A security flaw has been discovered in davenardella snap7 up to 1.4.3. Affected is the function TS7Worker::PerformFunctionWrite of the file … |
| [CVE-2026-138111](https://nvd.nist.gov/vuln/detail/CVE-2026-138111) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A security vulnerability has been detected in Armur-Ai Pentest-Swarm-AI up to 0.3.7. Affected by this issue is the function executeWithVars … |
| [CVE-2026-138112](https://nvd.nist.gov/vuln/detail/CVE-2026-138112) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was detected in metadist synaplan up to 5.6.6. This affects the function createApiKey of the file backend/src/Controller/Leg… |
| [CVE-2026-138113](https://nvd.nist.gov/vuln/detail/CVE-2026-138113) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A flaw has been found in metadist synaplan up to 5.6.6. This vulnerability affects the function getUserIdFromRequest of the file backend/src… |
| [CVE-2026-138166](https://nvd.nist.gov/vuln/detail/CVE-2026-138166) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability has been found in wxiaoqi Spring-Cloud-Platform up to 3.0. Affected by this vulnerability is the function RsaKeyHelper.gener… |
| [SPLOITUS-3A746D26-A1ED-50A0-A931-0B454A34303C](https://sploitus.com/exploit?id=3A746D26-A1ED-50A0-A931-0B454A34303C) | HIGH | Sploitus |  | Exploit for CVE-2026-99491 |
| [CVE-2026-138345](https://nvd.nist.gov/vuln/detail/CVE-2026-138345) | HIGH | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | Y Soft SAFEQ Cloud PC Client for Windows before 2026.09.03.4, when installed or reinstalled with the /USESERVICEACCOUNT or /RESETCONFIG opti… |
| [SPLOITUS-5A46B221-0A09-58EC-8296-E3B0B878B624](https://sploitus.com/exploit?id=5A46B221-0A09-58EC-8296-E3B0B878B624) | HIGH | Sploitus |  | Exploit for Race Condition in Linux Linux_Kernel |
| [CVE-2026-138341](https://nvd.nist.gov/vuln/detail/CVE-2026-138341) | HIGH | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | In KDE Smb4K before 4.0.7, the mount helper allows mounting shares with an SMB protocol version before 2.1 (e.g., version 1). NOTE: this iss… |
| [CVE-2026-138036](https://nvd.nist.gov/vuln/detail/CVE-2026-138036) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was detected in Free5GC up to 4.3.0. The impacted element is the function PostPoliciesProcedure of the file internal/sbi/pro… |
| [CVE-2026-138037](https://nvd.nist.gov/vuln/detail/CVE-2026-138037) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A flaw has been found in Open5GS up to 2.8.0. This affects the function ogs_pfcp_handle_create_urr of the file lib/pfcp/handler.c of the com… |
| [CVE-2026-138038](https://nvd.nist.gov/vuln/detail/CVE-2026-138038) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability has been found in Open5GS 2.8.0. This impacts the function nrf_nnrf_handle_nf_discover of the file src/nrf/nnrf-handler.c of… |
| [CVE-2026-138039](https://nvd.nist.gov/vuln/detail/CVE-2026-138039) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was found in Open5GS up to 2.8.0. Affected is the function smf_ue_find_by_imsi of the file src/smf/context.c of the componen… |
| [CVE-2026-138049](https://nvd.nist.gov/vuln/detail/CVE-2026-138049) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A security flaw has been discovered in OpenAirInterface oai-cn5g-nrf up to 2.2.1. This affects the function notify_subscribed_event of the f… |
| [CVE-2026-138051](https://nvd.nist.gov/vuln/detail/CVE-2026-138051) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A security vulnerability has been detected in OpenAirInterface oai-cn5g-upf up to 2.2.2. This issue affects the function pfcp_user_id_ie::lo… |
| [CVE-2026-138052](https://nvd.nist.gov/vuln/detail/CVE-2026-138052) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was detected in OpenAirInterface oai-cn5g-amf up to 2.2.2. Impacted is the function amf_sbi::discover_smf of the file src/am… |
| [CVE-2026-138086](https://nvd.nist.gov/vuln/detail/CVE-2026-138086) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A security vulnerability has been detected in wonderunit storyboarder 3.0.0. The impacted element is the function MobileServer of the file s… |
| [CVE-2026-138088](https://nvd.nist.gov/vuln/detail/CVE-2026-138088) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability has been found in SchneeHertz exhentai-manga-manager up to 1.6.16. Affected is the function mangaToLANraragiArchive of the f… |
| [CVE-2026-138089](https://nvd.nist.gov/vuln/detail/CVE-2026-138089) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was found in Youzan ZanProxy up to 5.1.0. Affected by this vulnerability is the function processRedirect of the file src/cor… |
| [CVE-2026-138104](https://nvd.nist.gov/vuln/detail/CVE-2026-138104) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A flaw has been found in ssssssss-team magic-api up to 2.2.2. Impacted is the function push of the file magic-api/src/main/java/org/ssssssss… |
| [CVE-2026-138108](https://nvd.nist.gov/vuln/detail/CVE-2026-138108) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was identified in plexand-ai plandex up to 2.2.1. This impacts the function GetPlanSettings of the file app/server/db/settin… |
| [CVE-2026-138200](https://nvd.nist.gov/vuln/detail/CVE-2026-138200) | MEDIUM | CVE (NVD), ENISA EUVD |  | A vulnerability was determined in D-Link DIR-629 1.03.B01. This impacts the function hedwigcgi_main of the file hedwig.cgi of the component … |
| [CVE-2026-138202](https://nvd.nist.gov/vuln/detail/CVE-2026-138202) | MEDIUM | CVE (NVD), ENISA EUVD |  | A security flaw has been discovered in Marmotedu iam up to 1.6.3. Affected by this vulnerability is the function newJWTAuth of the file conf… |
| [CVE-2026-138262](https://nvd.nist.gov/vuln/detail/CVE-2026-138262) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | WinFsp before 2.2.26323 contains a kernel pool out-of-bounds write vulnerability in FspEaBufferFromFileSystemValidate that allows unprivileg… |
| [CVE-2026-138295](https://nvd.nist.gov/vuln/detail/CVE-2026-138295) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | Net-SNMP snmpd through 5.9.5.2 and 5.10.pre1 before 5.10.pre3 contains a heap out-of-bounds write vulnerability in view_parse_oid() that all… |
| [CVE-2026-138301](https://nvd.nist.gov/vuln/detail/CVE-2026-138301) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | Assimp through 6.0.6 contains an integer overflow vulnerability in OgreBinarySerializer::ReadGeometryVertexBuffer that allows attackers to c… |
| [CVE-2026-138340](https://nvd.nist.gov/vuln/detail/CVE-2026-138340) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | KDE Smb4K before 4.0.8 mishandles '.' as the name of a share, a different vulnerability than CVE-2025-66003. |
| [CVE-2026-138053](https://nvd.nist.gov/vuln/detail/CVE-2026-138053) | LOW | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A flaw has been found in itsourcecode Event Management System 1.0. The affected element is an unknown function of the file /admin/manage_ven… |
| [CVE-2026-138054](https://nvd.nist.gov/vuln/detail/CVE-2026-138054) | LOW | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability has been found in itsourcecode Insurance Management System 1.0. The impacted element is an unknown function of the file sear… |
| [CVE-2026-138076](https://nvd.nist.gov/vuln/detail/CVE-2026-138076) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was identified in Gimanh taskview-community up to 1.56.0. This affects the function loginByCode of the file api/src/tv-modul… |
| [CVE-2026-138084](https://nvd.nist.gov/vuln/detail/CVE-2026-138084) | LOW | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A security flaw has been discovered in DefaultFuction Sales and Inventory Management System Project In PHP 1.0. Impacted is an unknown funct… |
| [CVE-2026-138085](https://nvd.nist.gov/vuln/detail/CVE-2026-138085) | LOW | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A weakness has been identified in ThingsBoard up to 4.2.2.7/4.3.1.7/4.4.0. The affected element is the function downloadTestReport of the fi… |
| [CVE-2026-138101](https://nvd.nist.gov/vuln/detail/CVE-2026-138101) | LOW | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A weakness has been identified in MassGen up to 0.1.97. This affects the function _generate_subagent_yaml_config of the file massgen/subagen… |
| [CVE-2026-138106](https://nvd.nist.gov/vuln/detail/CVE-2026-138106) | LOW | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was found in Sipeed PicoClaw up to 0.5.3. The impacted element is the function ReloadProviderAndConfig of the file pkg/agent… |
| [CVE-2026-138107](https://nvd.nist.gov/vuln/detail/CVE-2026-138107) | LOW | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was determined in nextlevelbuilder GoClaw up to 3.15.0-beta.233. This affects the function setupToolRegistry of the file cmd… |
| [CVE-2026-138110](https://nvd.nist.gov/vuln/detail/CVE-2026-138110) | LOW | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A weakness has been identified in VXControl PentAGI up to 2.2.0. Affected by this vulnerability is the function parseSandboxReport of the fi… |
| [CVE-2026-138168](https://nvd.nist.gov/vuln/detail/CVE-2026-138168) | LOW | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was determined in itsourcecode Insurance Management System 1.0. This affects an unknown part of the file updateClient.php. T… |
| [CVE-2026-138170](https://nvd.nist.gov/vuln/detail/CVE-2026-138170) | LOW | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A security flaw has been discovered in itsourcecode Event Management System 1.0. This issue affects some unknown processing of the file /adm… |
| [CVE-2026-138261](https://nvd.nist.gov/vuln/detail/CVE-2026-138261) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | Listmonk 2.3.0 through 7.0.0-beta.2 contains an information disclosure vulnerability that allows unauthenticated visitors to view draft, sch… |
| [CVE-2026-126988](https://nvd.nist.gov/vuln/detail/CVE-2026-126988) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | The Database for Contact Form 7, WPforms, Elementor forms plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'post_id… |
| [SPLOITUS-1A6DF262-D85B-596E-8995-9A22C9CDA3D4](https://sploitus.com/exploit?id=1A6DF262-D85B-596E-8995-9A22C9CDA3D4) | MEDIUM | Sploitus |  | Exploit for CVE-2026-99489 |
| [CVE-2026-138299](https://nvd.nist.gov/vuln/detail/CVE-2026-138299) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | CherryTree through 1.7.3 contains a LaTeX rendering filter bypass vulnerability in _is_latex_text_safe() that allows attackers to read local… |
| [CVE-2026-138081](https://nvd.nist.gov/vuln/detail/CVE-2026-138081) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A flaw has been found in alexta69 MeTube up to 2026.09.23. This affects the function _read_json_request of the file /add of the component St… |
| [CVE-2026-138092](https://nvd.nist.gov/vuln/detail/CVE-2026-138092) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A security flaw has been discovered in ggml-org llama.cpp up to 0.8.0. This vulnerability affects the function ggml_roll of the file ggml/sr… |
| [CVE-2026-138167](https://nvd.nist.gov/vuln/detail/CVE-2026-138167) | LOW | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was found in OpenHands software-agent-sdk up to 1.64.1. Affected by this issue is the function FileSettingsStore.load of the… |
| [EUVD-2026-137707](https://euvd.enisa.europa.eu/vulnerability/EUVD-2026-137707) | MEDIUM | ENISA EUVD |  | A weakness has been identified in itsourcecode Event Management System 1.0. Affected by this issue is some unknown functionality of the file… |
| [CVE-2026-138047](https://nvd.nist.gov/vuln/detail/CVE-2026-138047) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was identified in dcatadmin Dcat-Admin 2.2.2-beta. Affected by this issue is the function getDatabaseColumns of the file src… |
| [CVE-2026-138169](https://nvd.nist.gov/vuln/detail/CVE-2026-138169) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A vulnerability was identified in itsourcecode Insurance Management System 1.0. This vulnerability affects unknown code of the file updateNo… |
| [CVE-2026-138255](https://nvd.nist.gov/vuln/detail/CVE-2026-138255) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | ELADMIN through 2.7 contains an authorization bypass vulnerability in the user export endpoint that allows department-scoped users to export… |
| [CVE-2026-138094](https://nvd.nist.gov/vuln/detail/CVE-2026-138094) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | A security vulnerability has been detected in ggml-org llama.cpp up to 0.6.0. Impacted is the function ggml_acc_impl of the file ggml/src/gg… |
| [CVE-2026-138300](https://nvd.nist.gov/vuln/detail/CVE-2026-138300) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | CherryTree through 1.7.3 contains a denial of service vulnerability that allows attackers to crash the application through uncaught std::sto… |
| [CVE-2026-5771](https://nvd.nist.gov/vuln/detail/CVE-2026-5771) | MEDIUM | CVE (NVD), ENISA EUVD, GitHub Advisory Database |  | The Loco Translate plugin for WordPress is vulnerable to Arbitrary File Write/Overwrite via Path Traversal in all versions up to, and includ… |
| [CVE-2026-84040](https://nvd.nist.gov/vuln/detail/CVE-2026-84040) | ? | CVE (NVD), GitHub Advisory Database |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| [MAL-0000-ghsa-malware-6670596421c16d24](https://osv.dev/vulnerability/MAL-0000-ghsa-malware-6670596421c16d24) | CRITICAL | OpenSSF Malicious Packages | npm:skilldrop-cli | Malicious package: skilldrop-cli |
| [MAL-0000-ghsa-malware-c0609efc9fddc112](https://osv.dev/vulnerability/MAL-0000-ghsa-malware-c0609efc9fddc112) | CRITICAL | OpenSSF Malicious Packages | npm:lilith-skill | Malicious package: lilith-skill |
| [MAL-2026-20745](https://osv.dev/vulnerability/MAL-2026-20745) | CRITICAL | OpenSSF Malicious Packages | npm:skilldrop-cli | Malicious code in skilldrop-cli (npm) |
| [MAL-2026-20746](https://osv.dev/vulnerability/MAL-2026-20746) | CRITICAL | OpenSSF Malicious Packages | npm:lilith-skill | Malicious code in lilith-skill (npm) |

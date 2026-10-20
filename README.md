# IIL-AS2Org-v2

This repository contains historical and current versions of our lab's v2 AS-to-Organization mapping datasets.

The methodology is described in a paper currently under submission to a peer-reviewed conference. We will add the paper link and full citation once the review process concludes.

This dataset (v2) builds on, and uses as one of its inputs, our lab's long-maintained [v1 AS2Org dataset](https://github.com/InetIntel/Dataset-AS-to-Organization-Mapping/). Going forward, we plan to stop publishing new v1 snapshots and adopt v2 as our lab's AS2Org dataset. If you need a newer v1 snapshot, please contact our lab.

**Paper:** under submission (link coming soon)

Please open an issue to report any inaccuracies in the dataset (include ASN, month, and evidence).

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22882985.svg)](https://doi.org/10.5281/zenodo.22882985)

## Quick start

- Latest snapshot: see the `data/` directory for monthly JSON snapshots.
- Recommended format for new users: `v2.1 + ff003`.
- File naming: `IIL-AS2Org.v{method}.ff{format}.YYYY-MM.json`

## Methodology versions

### Version 2.0 (v2.0)

Version 2.0 is the first released version of the v2 methodology, beginning with the January 2026 snapshot. It uses the multi-agent pipeline described in our paper: it constructs bounded work items from disagreements between prior AS2Org datasets and same-second-level-domain hints from AS2Web; extracts organization names from Whois descriptions; retrieves online corporate-relationship evidence; and makes a final AS-to-organization decision using the collected evidence.

Version 2.0 also introduces `pre_throttle_names`, a manually maintained, substring-matching input-reduction mechanism for two ultimate-parent families: China Telecom and NTT. It presents known organization-name variants belonging to the same parent together to the web-search and decision stages, reducing duplicate queries. This is only a prompt-level convenience: it does not require a final merge, and the model still decides whether the ASNs belong in the same sibling group.

### Version 2.1 (v2.1)

Version 2.1 begins with the August 2026 snapshot. It replaces `pre_throttle_names` with `ultimate_parent_families`, a manually validated ultimate-parent mechanism with the following changes:

1. Matching uses exact Whois organization-name matches rather than substring matches. This is safer because an incidental occurrence of a brand term cannot merge unrelated organizations.

2. Final dataset construction force-merges all ASNs that match a validated family under the same ultimate parent, regardless of how many discrepancy work items contain them or how individual AI decisions resolve them. This is the essential difference from v2.0: AI reasoning is intentionally scoped to individual work items and therefore cannot guarantee consistency across work items; `ultimate_parent_families` can.

3. Coverage expands from two to four families: China Telecom, NTT, Orange, and Vodafone. China Telecom and NTT were migrated from the previous substring rules to exact matching. The NTT family additionally includes Dimension Data, whose NTT relationship is independently supported by Whois description and PeeringDB fields.

4. The decision stage compacts ASNs with identical evidence before classification, then expands each decision back to all corresponding ASNs. Repeating equivalent ASN records provides no additional evidence and makes ASN-index bookkeeping more error-prone.

## File Formats

### File Format 3 (ff003)

The dataset separates organization-level information from ASN-level mappings:

```json
{
  "metadata": {
    "version": "v2.1",
    "file_format": "ff003",
    "method": "xxx",
    "snapshot_month": "2026-08",
    "documentation_url": "https://github.com/InetIntel/IIL-AS2Org-v2",
    "models": {
      "description_extraction": "gpt-5-mini",
      "web_search": "gpt-5.2",
      "decision": "gpt-5.2"
    }
  },
  "organizations": [
    {"orgID": "org-0", "Reference Names": ["xxx"]}
  ],
  "as2org": {
    "AS1": {
      "OrgID": "org-0",
      "Status": "xxx",
      "Note": "xxx",
      "Whois.Org": "xxx",
      "PDB.Org": "xxx",
      "Name": "xxx",
      "Descr": "xxx"
    }
  }
}
```

- `organizations` assigns an artificial `orgID` to each inferred organization. These IDs have no real-world meaning and are used only within the dataset. `Reference Names` contains the relevant organization names found in Whois and PeeringDB.
- `as2org` maps each ASN to its `OrgID` and retains the supporting mapping fields. `Status` and `Note` are described below.
- `metadata.models` records the models used for the three AI stages. All currently published snapshots use `gpt-5-mini` for description extraction and `gpt-5.2` for web search and the final decision.

### Status and Note

`Status` records whether a row went through the v2 pipeline (`resolved by IIL-AS2Org-v2`) or was carried over from the inputs unchanged (`no hint of error`). Manual post-process corrections never change `Status`; they are recorded in `Note`.

- `Manual merge` marks ASNs merged into a larger group because they belong to a validated ultimate-parent family that the AI stage saw in separate work items.
- `Manual split` marks ASNs detached from the group the AI stage assigned, based on documented ownership evidence.

Only ASNs whose grouping was actually changed are marked, and only the smaller side of each change. Where the AI result already agrees with the manual knowledge, nothing is marked.

## Dataset naming

We name each dataset by methodology version and file-format version. For example, `IIL-AS2Org.v2.1.ff003.2026-08.json` is generated using methodology version 2.1 in file format 3. `YYYY-MM` identifies the monthly snapshot.

## Citation

If you use this dataset, please cite the Zenodo **concept DOI**:
https://doi.org/10.5281/zenodo.22882985

```bibtex
@software{chen_iil_as2org_v2_concept,
  author       = {Chen, Zhiyi and others},
  title        = {IIL-AS2Org-v2},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.22882985},
  url          = {https://doi.org/10.5281/zenodo.22882985},
  note         = {Concept DOI (all versions). For a specific snapshot/release, please cite the corresponding Zenodo version DOI.}
}
```

If you find the methodology or framework described in our paper useful, please also cite it. The paper is currently under submission; we will add its citation here once it is available.

```bibtex
@misc{placeholder_paper,
  title        = {TBD (paper under submission)},
  author       = {TBD},
  year         = {2026},
  note         = {Paper URL: TBD}
}
```

## LICENSE / Acceptable Use Agreement (AUA)

The dataset is publicly accessible in this GitHub repository. However, any access and use of the data is subject to the Acceptable Use Agreement (AUA) and license terms provided by Georgia Tech.

See the [LICENSE](LICENSE) file for details.

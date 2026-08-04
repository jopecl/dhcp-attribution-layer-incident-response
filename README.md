# A DHCP Attribution Layer for Incident Response

A network-management design study proposing a lightweight, vendor-neutral
**attribution layer**: a way to standardise how DHCP lease events and
access-layer attachment evidence are recorded and queried, so that an incident
responder can turn *"IP address X at time T"* into *"this host, on this port"* —
without a commercial SIEM, NAC or IPAM platform.

Individual assignment, 4th year, Universitat Pompeu Fabra (2026).

## The problem

When an alert names an IP address and a timestamp, the analyst's first question
is which physical machine that was. Answering it means correlating a DHCP lease
against access-layer evidence — switchport, VLAN, Wi-Fi association — and those
records typically live in different systems, in different formats, with
different retention. Organisations that can answer the question quickly have
generally bought a platform that answers it for them.

The study asks what the minimum viable alternative looks like.

## The proposal

An AS-IS analysis of how attribution works today, then a TO-BE design built
from three components:

| Component | Responsibility |
|---|---|
| **Event Exporter** | Normalises DHCP lease events and access-layer attachment evidence (switchport, VLAN, Wi-Fi association) into a common record format at the source |
| **Attribution Service** | Correlates and stores those records so that an IP-plus-timestamp resolves to a host and a point of attachment |
| **Query API / CLI** | Exposes the lookup to an analyst or to an automated playbook |

Query responses carry a **confidence indicator** rather than a bare answer —
attribution degrades when evidence is partial, stale or contradictory, and the
design makes that visible instead of hiding it behind a single result.

The emphasis throughout is vendor-neutrality: the record format and the
correlation logic are specified so they can sit on top of whatever DHCP server
and access switches an organisation already runs.

## Contents

Two documents, both covering the same work:

| File | Size | What it is |
|---|---|---|
| `docs/dhcp-attribution-layer-paper.pdf` | 209 KB | The 4-page written paper — AS-IS analysis, TO-BE proposal, design decisions and 4 references. The full argument. |
| `docs/dhcp-attribution-layer-slides.pdf` | 638 KB | The 11-slide presentation deck. Carries one figure the paper does not restate in text. |

They are genuinely different documents, not two exports of one file — different
page counts, different layouts, different content emphasis.

## Note on scope

This is a **design study, not an implementation.** There is no source code in
this repository — the deliverable was the written specification and its
defence. If you are looking for the components described above as working
software, they do not exist here.

## Author

José Mª Pérez Clar

Course instructor: Genís Margarit Contel.

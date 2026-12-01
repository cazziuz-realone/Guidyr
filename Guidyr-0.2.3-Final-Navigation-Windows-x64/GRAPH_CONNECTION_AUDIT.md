# Passive connection audit - 0.1.1

Exact release 3.29.0: GGG commit 1cc74927e54dae41e34262380d1f9aa9ec02d5d4. Complete fixture/provenance retained. The supplied Ranger build explicitly uses 3_29; no nearby version was substituted.

The official orbit-position equations match the implementation: group center plus sin(angle)*radius for X and minus cos(angle)*radius for Y, including verified nonuniform orbit tables. Long raw relationships have semantic meaning rather than indicating a reason to trim lines by length.

Examples: Ranger class start 50459 to Deadeye ascendancy root 56856 is about 9640 world units; Ascendant Path of the Templar 54877 to Damage and Mana 20228 is about 11935. PoB's PassiveTree connector construction excludes class-start/mastery/proxy relationships and mismatched ascendancy regions from ordinary connectors. Guidyr previously drew all positioned raw links; the planner had partial guards but no shared explicit edge classification.

PassiveGraph.EdgeKind now distinguishes OrdinaryAllocation, ClassAscendancyRelationship, MasteryAssociation and SpecialMechanic. Raw links remain available in the normalized graph and complete original JSON remains cached. AllocationLinks is used in connectivity, eligibility and BFS/path generation. Rendering uses the same ordinary-edge test. No arbitrary distance threshold removes edges. Mastery eligibility remains a separate same-group notable/effect rule. Unsupported mechanics remain blocked.

3_29: 2987 positioned nodes, 2659 ordinary undirected edges, 1400 directed nonordinary relationships. The seven Ranger stages validate sequentially from the correct class root. Templar class root is 61525; Damage and Mana is ordinarily reachable, while cross-ascendancy relationships are excluded. The actual original Templar export was not supplied.

References inspected 2026-11-25: https://github.com/grindinggear/skilltree-export and https://github.com/PathOfBuildingCommunity/PathOfBuilding/blob/dev/src/Classes/PassiveTree.lua (connector construction and ProcessNode). No PoB source was incorporated into Guidyr. Public reference downloads were kept in this chat's work folder; assets came only from public GGG export commits, never game installation files.

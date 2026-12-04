# Jawid


Senior blockchain security auditor with over a decade of experience analyzing complex systems. Active Ethereum contributor since 2016, with 4+ years of professional experience assessing protocol and smart contract security across multiple blockchain ecosystems.

Currently a Senior Security Engineer at Verified by Humans, previously at Defense [by Thesis] and Least Authority, contributing to security assessments of 40+ projects spanning smart contracts, cross-chain infrastructure, and protocol-level architectures.

Focused on identifying systemic and protocol-level vulnerabilities through rigorous reasoning about trust boundaries, state transitions, economic assumptions, and adversarial edge cases. Combines detailed code analysis with architecture review and direct collaboration with protocol teams to uncover subtle, high-impact risks.

Particularly interested in the security, correctness, and privacy properties of decentralized financial infrastructure.


## Public Security Assessments

### Selected High-Impact Findings:

1. **Duplicate Liquidations Can Drain Protocol Assets**

    _Templar Protocol Smart Contracts — Critical_ · [Report](PDFs/250701_Defense_by_Thesis-Templar_Smart_Contracts_Final_Security_Audit_Report.pdf)

2. **Conflicting UTXO Management Rules May Eventually Lead to Bridge Lockup**

    _Satoshi Bridge Smart Contracts — High_ · [Report](PDFs/250812_Defense_by_Thesis-NEAR_Satoshi_Bridge_Smart_Contracts_Final_Audit_Report.pdf)

3. **Boost Is Not Revalidated on veBTC Principal-Changing Operations**

    _Mezo Earn Smart Contracts — High_ · [Report](PDFs/260130_Defense_by_Thesis-Mezo_Earn_Final_Audit_Report.pdf)

4. **Free Borrowing by Borrowing at the Start and Repaying at the End of a Time Chunk**

    _Templar Protocol Smart Contracts — High_ · [Report](PDFs/250701_Defense_by_Thesis-Templar_Smart_Contracts_Final_Security_Audit_Report.pdf)

5. **veNFTs With Active Gauge Votes Can Be Deposited Into Managed veNFTs (Fork-Inherited Gauge Voting Power Desynchronization from Aerodrome Design)**

    _Mezo Earn Smart Contracts — High_ · [Report](PDFs/260130_Defense_by_Thesis-Mezo_Earn_Final_Audit_Report.pdf)

6. **Deposit Messages Containing `extra_msg` Can Be Directly Submitted to `verify_deposit`**

    _Satoshi Bridge Smart Contracts — High_ · [Report](PDFs/250812_Defense_by_Thesis-NEAR_Satoshi_Bridge_Smart_Contracts_Final_Audit_Report.pdf)

7. **User Can Mint Owed Fees as stBTC Resulting in Paying Zero Fees to the Portal**

    _stBTC Smart Contracts — High_ · [Report](PDFs/240808_Thesis_Defense-Mezo-Acre_stBTC_Smart_Contracts_Security_Audit_Report.pdf)

8. **`calc_pnl_long` Function Can Prevent Closure of Valid Positions and Deprive the User From Receiving Profit**

    _Velar Vyper Smart Contracts — High_ · [Report](PDFs/240717_Thesis_Defense-Velar_Vyper_Smart_Contracts_Security_Audit_Report.pdf)

9. **Incorrect Implementation of addVestingScheduleAllocation and removeVestingScheduleAllocation (Multiple vesting accounting invariant violations)**

    _Data Lake Token Vesting Smart Contracts — Severity not specified in the report_ · [Report](PDFs/LA/LeastAuthority_Data%20Lake%20Token_Vesting_Smart%20Contracts_Final_Audit_Report.pdf)

<!-- **Deposited Tokens Can Be Redeemed (Governance Violation)**

    _NEOKingdom DAO Smart Contracts — severity not specified in the report_ · [Report](PDFs/LA/NEOkingdom_DAO_Smart_Contracts_Final_Audit_Report_Updated.pdf) -->

10. **Collateral Can Be Lost if Added During the Liquidation Process**

    _Templar Protocol Smart Contracts — High_ · [Report](PDFs/250701_Defense_by_Thesis-Templar_Smart_Contracts_Final_Security_Audit_Report.pdf)

<!-- **Incorrect Cutting of Cube Secure Payload From Message Data**

    _Cube3 Smart Contracts — severity not specified in the report_ · [Report](PDFs/LA/Cube3_Smart_Contracts_Final_Audit_Report_Least_Authority.pdf) -->
   
---

### Selected Audit Engagements

Finding IDs follow the linked report. Least Authority reports use letters for issues and numbers for suggestions. An asterisk (*) marks a shared finding.

[1] **Loop Wallet:** AI-assisted discovery with independent validation.

<table>
  <thead>
    <tr>
      <th>Client</th>
      <th>Project Name</th>
      <th>Final Report Date</th>
      <th>Report</th>
      <th>Type</th>
      <th>Language</th>
      <th>My Findings</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong><a href="https://docs.fivenorth.io/">Five North</a></strong></td>
      <td><strong>Loop Wallet<sup>[1]</sup></strong></td>
      <td><strong>Jul 29, 2026</strong></td>
      <td><strong><a href="PDFs/VBH/260729_VBH__FiveNorth_Loop_Wallet_Public_Summary_Audit_Report.pdf">PDF</a></strong></td>
      <td><strong>Wallets</strong></td>
      <td><strong>Go, JavaScript</strong></td>
      <td><strong>3.3-3.6, 3.7-3.10, 4.2-4.6, 5.2-5.9, 6.2-6.7, 8.2-8.6</strong></td>
    </tr>
    <tr>
      <td><a href="https://www.mezo.org/"><strong>Mezo</a></strong></td>
      <td><strong>Mezo Earn Smart Contracts</strong></td>
      <td><strong>Jan 30, 2026</strong></td>
      <td><strong><a href="PDFs/260130_Defense_by_Thesis-Mezo_Earn_Final_Audit_Report.pdf">PDF</a></strong></td>
      <td><strong>Smart Contracts</strong></td>
      <td><strong>Solidity</strong></td>
      <td><strong>1, 2, 3, 4, 5, 6, 8, 9</strong></td>
    </tr>
    <tr>
      <td><a href="https://threshold.network/">Threshold Labs</a></td>
      <td>Beta Signer Allowlist & Bridge Fee Rebates</td>
      <td>Sep 25, 2025</td>
      <td><a href="PDFs/250925_Defense_by_Thesis_tLabs_Smart_Contracts_Final_Audit_Report.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>1, 2, 3, 4, 5, 6</td>
    </tr>
    <tr>
      <td><a href="https://midl.xyz/">Midl Execution Layer</a></td>
      <td>Midl Runes Indexation</td>
      <td>Sep 17, 2025</td>
      <td><a href="PDFs/250917_Defense_by_Thesis-Midl_Runes_Indexation_Final_Security_Audit_Report.pdf">PDF</a></td>
      <td>BTC Indexer</td>
      <td>Rust</td>
      <td>2, 5</td>
    </tr>
    <tr>
      <td><a href="https://www.mezo.org/">Mezo</a></td>
      <td>MezoBridge Smart Contract</td>
      <td>Sep 10, 2025</td>
      <td><a href="PDFs/250910_Defense_by_Thesis-MezoBridge_Smart_Contract_Final_Audit_Report.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>1, 3</td>
    </tr>
    <tr>
      <td><strong><a href="https://www.rhea.finance/">Rhea Finance</a></strong></td>
      <td><strong>Satoshi Bridge</strong></td>
      <td><strong>Aug 12, 2025</strong></td>
      <td><strong><a href="PDFs/250812_Defense_by_Thesis-NEAR_Satoshi_Bridge_Smart_Contracts_Final_Audit_Report.pdf">PDF</a></strong></td>
      <td><strong>BTC&lt;&gt;NEAR Bridge</strong></td>
      <td><strong>Rust</strong></td>
      <td><strong>1, 2, 3</strong></td>
    </tr>
    <tr>
      <td><strong><a href="https://www.templarfi.org/">Templar Protocol</a></strong></td>
      <td><strong>Templar Smart Contracts</strong></td>
      <td><strong>Jul 1, 2025</strong></td>
      <td><strong><a href="PDFs/250701_Defense_by_Thesis-Templar_Smart_Contracts_Final_Security_Audit_Report.pdf">PDF</a></strong></td>
      <td><strong>Smart Contracts</strong></td>
      <td><strong>Rust</strong></td>
      <td><strong>1, 4, 5, 6, 7, 10, 11, 12, 13, 14*, 15, 16, 18, 19</strong></td>
    </tr>
    <tr>
      <td><a href="https://www.coffer.network/">Coffer Network</a></td>
      <td>Coffer Smart Contracts</td>
      <td>Jan 23, 2025</td>
      <td><a href="PDFs/250123_Defense_by_Thesis-Coffer_Network_Smart_Contracts_Security_Audit_Report.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>2, 3, 4, 5, 6, 7, 8, 9*,   10, 11*</td>
    </tr>
    <tr>
      <td><a href="https://www.ref.finance/">NEAR Satoshi Protocol</a></td>
      <td>NEAR Satoshi Protocol Smart Contracts</td>
      <td>—</td>
      <td>Private (audited November 2024)</td>
      <td>Smart Contracts</td>
      <td>Rust</td>
      <td>Private</td>
    </tr>
    <tr>
      <td>
        <a href="https://acre.fi/">Acre</a> &amp;
        <a href="https://info.mezo.org/">Mezo</a>
      </td>
      <td>stBTC Smart Contracts</td>
      <td>Aug 8, 2024</td>
      <td><a href="PDFs/240808_Thesis_Defense-Mezo-Acre_stBTC_Smart_Contracts_Security_Audit_Report.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>1, 2, 5, 6</td>
    </tr>
    <tr>
      <td><a href="https://www.velar.co/">Velar Labs</a></td>
      <td>Vyper Smart Contracts</td>
      <td>Jul 9, 2024</td>
      <td><a href="PDFs/240717_Thesis_Defense-Velar_Vyper_Smart_Contracts_Security_Audit_Report.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Vyper</td>
      <td>5, 6, 7, 8, 9, 10, 11*, 15, 20, 21, 22, 23, 24 </td>
    </tr>
    <tr>
      <td><a href="https://divastaking.com/">Diva Staking</a></td>
      <td>Diva Smart Contracts</td>
      <td>—</td>
      <td>Private (audited April–May 2024)</td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>Private</td>
    </tr>
    <tr>
      <td><a href="https://threshold.network/">Threshold Network</a></td>
      <td>tBTC Base Smart Contracts</td>
      <td>Apr 11, 2024</td>
      <td><a href="PDFs/240411_Thesis_Defense-Threshold_tBTC_Base_Smart_Contracts_Security_Audit_Report.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>1*, 2, 3, 4, 5*, 6*, 7*</td>
    </tr>
    <tr>
      <td><a href="https://info.mezo.org/">Mezo</a></td>
      <td>Portal Smart Contracts</td>
      <td>Mar 14, 2024</td>
      <td><a href="PDFs/240314_Thesis_Defense-Mezo_Portal_Smart_Contracts_Security_Audit_Report.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>1, 3, 4*, 5, 6, 8*, 9*, 10, 11</td>
    </tr>
    <tr>
      <td><a href="https://www.cube3.ai/">Cube3 Protocol</a></td>
      <td>Cube3 smart contracts</td>
      <td>Oct 9, 2023</td>
      <td><a href="PDFs/LA/Cube3_Smart_Contracts_Final_Audit_Report_Least_Authority.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>C, D, 3, 4, 5, 6</td>
    </tr>
    <tr>
      <td><a href="https://filfi.io/">FilFi</a></td>
      <td>Filfi smart contracts</td>
      <td>Sep 25, 2023</td>
      <td><a href="PDFs/LA/FilFi_Smart_Contracts_Final_Audit_Report_Least_Authority.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>A, B, F*,   1, 2, 7, 8, 9, 10, 11, 12*</td>
    </tr>
    <tr>
      <td><a href="https://www.neokingdom.org/">NEOKingdom DAO</a></td>
      <td>DAO smart contracts</td>
      <td>Sep 25, 2023</td>
      <td><a href="PDFs/LA/NEOkingdom_DAO_Smart_Contracts_Final_Audit_Report_Updated.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>A, B, C, D,   3, 4</td>
    </tr>
    <tr>
      <td><a href="https://worldcoin.org/">Worldcoin</a></td>
      <td>Groth16 Verifier in the EVM smart contract</td>
      <td>Aug 25, 2023</td>
      <td><a href="PDFs/LA/Worldcoin_Groth16_Verifier_in_EVM_Smart_Contract_Final_Audit_Report.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>No individual findings claimed</td>
    </tr>
    <tr>
      <td><a href="https://golem.foundation/projects">Golem Foundation</a></td>
      <td>Octant smart contracts</td>
      <td>Jul 20, 2023</td>
      <td><a href="PDFs/LA/Golem_Foundation_Octant_Smart_Contracts_3rd_Review_Final_Audit_Report.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>5, 6, 7, 8, 9</td>
    </tr>
    <tr>
      <td><a href="https://avalabs.org">Ava Labs</a></td>
      <td>Teleporter Smart Contracts</td>
      <td>Jul 7, 2023</td>
      <td><a href="PDFs/LA/Ava_Labs_Bridge_Smart_Contracts_Final_Audit_Report.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>A, B, C,   5, 6, 7*, 8*, 9*</td>
    </tr>
    <tr>
      <td><a href="https://data-lake.co/">Data Lake</a></td>
      <td>Consent smart contracts</td>
      <td>Dec 19, 2022</td>
      <td><a href="PDFs/LA/221222_Data_Lake_Consents_Smart_Contracts_Final_Audit_Report.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>A</td>
    </tr>
    <tr>
      <td><a href="https://data-lake.co/">Data Lake</a></td>
      <td>Token Vesting smart contracts</td>
      <td>Dec 5, 2022</td>
      <td><a href="PDFs/LA/LeastAuthority_Data%20Lake%20Token_Vesting_Smart%20Contracts_Final_Audit_Report.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>A, B, C, E, G,   1*, 2*, 3, 4, 6*, 7*</td>
    </tr>
    <tr>
      <td><a href="https://sovryn.com/">Sovryn</a></td>
      <td>Bi-directional FastBTC</td>
      <td>Sep 2, 2022</td>
      <td><a href="PDFs/LA/LeastAuthority_Sovryn_Bi-directional_FastBTC_Final_Audit_Report.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>No individual findings claimed</td>
    </tr>
    <tr>
      <td><a href="https://endaoment.org/">Endaoment</a></td>
      <td>V2 smart contracts</td>
      <td>Jul 20, 2022</td>
      <td><a href="PDFs/LA/LeastAuthority_Endaoment_V2_Smart_Contracts_Final_Audit_Report.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>1, 2, 3</td>
    </tr>
    <tr>
      <td><a href="https://piswap.xyz/">PiSwap Protocol</a></td>
      <td>PiSwap smart contracts</td>
      <td>May 20, 2022</td>
      <td><a href="PDFs/LA/LeastAuthority_PiSwap_Protocol_Smart_Contracts_Final_Audit_Report.pdf">PDF</a></td>
      <td>Smart Contracts</td>
      <td>Solidity</td>
      <td>1, 2</td>
    </tr>
  </tbody>
</table>

## Expertise

- **Ecosystems** — Ethereum/EVM, Bitcoin, NEAR, Canton.
- **Security domains** — DeFi lending, staking and rewards, DAO governance, cross-chain bridges, and wallets.
- **Methods and tools** — Manual code review, protocol architecture review, threat modeling, invariant analysis, Foundry fuzz and invariant testing, and AI-assisted audit workflows.
- **Languages** — Solidity, Rust, Vyper, DAML, TypeScript, JavaScript, Go, Java.


## Keywords

#audit #auditor

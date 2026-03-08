<html>
<body>
<!--StartFragment--><p dir="auto" style="white-space: pre-wrap;"><strong>SOC 2 Compliance Master Table</strong></p>
<p dir="auto" style="white-space: pre-wrap;">Below is a clean, exam-ready <strong>master reference table</strong> summarizing SOC 2 compliance. It covers:</p>
<ul dir="auto">
<li>Trust Services Criteria (TSC) overview</li>
<li>Security Common Criteria (CC1–CC9) mapped to COSO 17 Principles</li>
<li>Control types and examples</li>
<li>Typical evidence auditors request</li>


</html>
</div></div><div><div style="height: 1px; width: 766px;"></div></div><div></div></div>
<p dir="auto" style="white-space: pre-wrap;"><strong>Additional Criteria Tables (when scoped)</strong></p>
<p dir="auto" style="white-space: pre-wrap;"><strong>Availability (A1)</strong></p>
<ul dir="auto">
<li>A1.1 Capacity monitoring</li>
<li>A1.2 Backup &amp; recovery infrastructure</li>
<li>A1.3 Recovery plan testing
<strong>Evidence</strong>: SLA reports, backup logs, DR test results</li>
</ul>
<p dir="auto" style="white-space: pre-wrap;"><strong>Confidentiality (C1)</strong></p>
<ul dir="auto">
<li>C1.1 Identify &amp; maintain confidential info</li>
<li>C1.2 Secure disposal
<strong>Evidence</strong>: Data classification policy, disposal logs</li>
</ul>
<p dir="auto" style="white-space: pre-wrap;"><strong>Processing Integrity (PI1)</strong></p>
<ul dir="auto">
<li>PI1.1–PI1.5 Input/output accuracy, completeness, timeliness
<strong>Evidence</strong>: Reconciliation reports, processing logs</li>
</ul>
<p dir="auto" style="white-space: pre-wrap;"><strong>Privacy (P1–P8)</strong></p>
<ul dir="auto">
<li>Notice, consent, collection, use/retention/disposal, access, disclosure, quality, monitoring
<strong>Evidence</strong>: Privacy policy, consent records, breach notification logs, DPA contracts</li>
</ul>
<hr>
<h3 dir="auto">Detailed SOC 2 Notes (Comprehensive Reference)</h3>
<h4 dir="auto">1. What is SOC 2?</h4>
<ul dir="auto">
<li>Voluntary <strong>attestation</strong> (not certification) issued by a <strong>CPA firm</strong> (Service Auditor).</li>
<li>Reports on <strong>controls</strong> relevant to <strong>Trust Services Criteria</strong> (TSC).</li>
<li>Goal: Prove the organization’s system is <strong>safe, secure, and reliable</strong> for customers.</li>
<li>Two types:<ul dir="auto">
<li><strong>Type I</strong> → Point-in-time (design &amp; implementation “as of” a date)</li>
<li><strong>Type II</strong> → Over a period (design + <strong>operating effectiveness</strong> over 3–12 months — most common &amp; valuable)</li>
</ul></li>
</ul>
<h4 dir="auto">2. Report Structure (Standard AICPA Format)</h4>
<ul dir="auto">
<li><strong>Section I</strong> — Independent Service Auditor’s Report (the opinion: unqualified/qualified/adverse)</li>
<li><strong>Section II</strong> — Management’s Assertion</li>
<li><strong>Section III</strong> — <strong>System Description</strong> (also called “Description of the Service Organization’s System”) — management’s responsibility</li>
<li><strong>Section IV</strong> — Tests of Controls &amp; Results (auditor’s work)</li>
</ul>
<p dir="auto" style="white-space: pre-wrap;"><strong>Section III is known as: System Description</strong> (correct answer).</p>
<h4 dir="auto">3. COSO Framework (17 Principles)</h4>
<p dir="auto" style="white-space: pre-wrap;">SOC 2 Security (CC1–CC5) is built on the <strong>COSO 2013 Internal Control Framework</strong>:</p>
<ul dir="auto">
<li>Control Environment (5 principles)</li>
<li>Risk Assessment (4)</li>
<li>Control Activities (3)</li>
<li>Information &amp; Communication (3)</li>
<li>Monitoring Activities (2)</li>
</ul>
<p dir="auto" style="white-space: pre-wrap;"><strong>Principle 12</strong> (CC5.3) is especially important: “The entity deploys control activities through policies that establish what is expected and in procedures that put policies into action.”</p>
<h4 dir="auto">4. Control Types (Critical Distinction)</h4>
<ul dir="auto">
<li><strong>Preventative</strong> — Stops bad things (e.g., approval gate before migration)</li>
<li><strong>Detective</strong> — Finds bad things (e.g., access review, monitoring alerts)</li>
<li><strong>Corrective</strong> — Fixes after detection (e.g., incident response, rollback)</li>
<li><strong>Compensating</strong> — Alternative when primary control is hard (e.g., extra monitoring when full SoD not possible)</li>
</ul>
<h4 dir="auto">5. Key Policies &amp; Controls You Must Have</h4>
<ul dir="auto">
<li>Ethics / Code of Conduct</li>
<li>Security Policy</li>
<li>HR / Onboarding / Termination Policy</li>
<li>User Access Review (quarterly/annual — covers <strong>ALL</strong> systems with user accounts)</li>
<li>Change Management Policy (Dev/QA/Prod separation, ticketing, testing, approval, SoD)</li>
<li>Incident Response Plan</li>
<li>Business Continuity &amp; Disaster Recovery Plan</li>
<li>Data Classification &amp; Asset Inventory</li>
<li>Vendor / Sub-service Organization Management</li>
<li>Endpoint Management &amp; Anti-Malware</li>
</ul>
<h4 dir="auto">6. Onboarding Requirements (Must Cover All)</h4>
<ul dir="auto">
<li>Company overview training</li>
<li>Role-specific training</li>
<li>Security awareness training</li>
<li>Access provisioning (least privilege)
→ <strong>All of the above</strong> is correct.</li>
</ul>
<h4 dir="auto">7. Change Management Best Practices (CC8.1)</h4>
<ul dir="auto">
<li>Formal policy + ticketing system</li>
<li>Separate environments (Dev / QA / Prod)</li>
<li>Developers cannot push to Prod without approval</li>
<li>Testing + approval + SoD evidence</li>
<li>Emergency change process defined</li>
<li>Audit walkthrough + sample testing required</li>
</ul>
<h4 dir="auto">8. User Access Review (Minimum Scope)</h4>
<p dir="auto" style="white-space: pre-wrap;"><strong>All systems used by the organisation that have user accounts</strong> (not just email/IdP or critical systems).</p>
<h4 dir="auto">9. Data Classification – Highest Protection</h4>
<p dir="auto" style="white-space: pre-wrap;"><strong>Personal health care information (PHI)</strong> requires the highest level (HIPAA-level safeguards).</p>
<h4 dir="auto">10. Risk Rating Formula</h4>
<p dir="auto" style="white-space: pre-wrap;"><strong>Risk Rating = Impact × Likelihood</strong> (product, not sum or division).</p>
<h4 dir="auto">11. Audit Lifecycle (Typical Sequence)</h4>
<ol dir="auto">
<li>Gap analysis / readiness assessment</li>
<li>Select CPA firm</li>
<li>Define scope &amp; System Description (Section III)</li>
<li>Implement &amp; document controls</li>
<li>Evidence collection over period (Type II)</li>
<li>Audit fieldwork</li>
<li>Management representation letter (mandatory)</li>
<li>Draft → Final report + opinion</li>
<li>Post-audit: remediate, lessons learned, plan next cycle</li>
</ol>
<p dir="auto" style="white-space: pre-wrap;"><strong>Findings trend</strong>: Usually <strong>more</strong> in Year 1 (new controls). Year 2+ typically fewer or stable as maturity improves → “Companies tend to have more findings in the 2nd year” = <strong>FALSE</strong>.</p>
<h4 dir="auto">12. Management Responsibilities</h4>
<ul dir="auto">
<li>Create System Description (Section III)</li>
<li>Provide <strong>Management Representation Letter</strong> (mandatory document)</li>
<li>Remediate findings</li>
<li>Maintain controls year-round</li>
</ul>
<h4 dir="auto">13. Glossary (Key Terms)</h4>
<ul dir="auto">
<li><strong>Deviation</strong> — exception/finding in testing</li>
<li><strong>CUEC</strong> — Complementary User Entity Controls</li>
<li><strong>Sub-service organization</strong> — carve-out or inclusive</li>
<li><strong>CIA Triad</strong> — Confidentiality, Integrity, Availability</li>
<li><strong>SoD</strong> — Segregation of Duties (e.g., developer cannot deploy own code)</li>
<li><strong>Endpoint Management Tool</strong> — Manage, monitor, detect non-compliance &amp; alert on threats (TRUE statement)</li>
</ul>
<h4 dir="auto">14. Post-Report Actions (After Final Report)</h4>
<ul dir="auto">
<li>Internal recap: what went well / what didn’t</li>
<li>Remediate any findings</li>
<li>Share report securely</li>
<li>Plan next audit</li>
<li>Continuous monitoring &amp; automation</li></ul><!--EndFragment-->
</body>
</html>
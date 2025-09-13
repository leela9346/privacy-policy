<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vinn.AI — Privacy Policy</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #2563eb;
            --primary-dark: #1e40af;
            --secondary: #3b82f6;
            --accent: #38bdf8;
            --light: #f8fafc;
            --dark: #0f172a;
            --gray: #64748b;
            --border: #e2e8f0;
            --success: #10b981;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #334155;
            background: linear-gradient(135deg, #f1f5f9 0%, #e2e8f0 100%);
            padding-bottom: 2rem;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }
        
        header {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white;
            padding: 2rem 0;
            margin-bottom: 2rem;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 1rem;
        }
        
        .logo i {
            font-size: 2.5rem;
        }
        
        .logo-text {
            font-size: 1.8rem;
            font-weight: 700;
        }
        
        h1 {
            font-size: 2.5rem;
            margin-bottom: 0.5rem;
        }
        
        .effective-date {
            font-style: italic;
            opacity: 0.9;
            font-size: 1.1rem;
        }
        
        .short-version {
            background-color: white;
            border-radius: 10px;
            padding: 2rem;
            margin-bottom: 2rem;
            border-left: 6px solid var(--accent);
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
        }
        
        .short-version h2 {
            color: var(--primary);
            margin-bottom: 1.5rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }
        
        .short-version h2 i {
            color: var(--accent);
        }
        
        .policy-content {
            display: grid;
            grid-template-columns: 1fr;
            gap: 1.5rem;
        }
        
        .policy-section {
            background-color: white;
            border-radius: 10px;
            padding: 1.8rem;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s, box-shadow 0.3s;
            border-left: 4px solid var(--accent);
        }
        
        .policy-section:hover {
            transform: translateY(-5px);
            box-shadow: 0 6px 12px rgba(0, 0, 0, 0.1);
        }
        
        .policy-section h2 {
            color: var(--dark);
            margin-bottom: 1.2rem;
            font-size: 1.5rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }
        
        .policy-section h2 i {
            color: var(--primary);
            font-size: 1.3rem;
        }
        
        .policy-section p, .policy-section ul {
            margin-bottom: 1rem;
            color: var(--gray);
        }
        
        .policy-section ul {
            padding-left: 1.8rem;
        }
        
        .policy-section li {
            margin-bottom: 0.7rem;
            position: relative;
        }
        
        .policy-section li:before {
            content: "•";
            color: var(--accent);
            font-weight: bold;
            display: inline-block;
            width: 1em;
            margin-left: -1em;
        }
        
        .highlight {
            background-color: rgba(56, 189, 248, 0.1);
            padding: 0.2rem 0.5rem;
            border-radius: 4px;
            font-weight: 500;
        }
        
        .contact-info {
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            border-radius: 10px;
            padding: 2.5rem;
            margin-top: 3rem;
            text-align: center;
            box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);
            color: white;
        }
        
        .contact-info h2 {
            margin-bottom: 1.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.5rem;
        }
        
        .contact-email {
            font-weight: bold;
            font-size: 1.2rem;
            color: white;
            text-decoration: none;
            display: inline-block;
            margin: 0.5rem;
            padding: 0.5rem 1rem;
            background-color: rgba(255, 255, 255, 0.2);
            border-radius: 6px;
            transition: background-color 0.3s;
        }
        
        .contact-email:hover {
            background-color: rgba(255, 255, 255, 0.3);
        }
        
        footer {
            text-align: center;
            padding: 2rem 0;
            margin-top: 3rem;
            color: var(--gray);
            font-size: 0.9rem;
        }
        
        .back-to-top {
            position: fixed;
            bottom: 2rem;
            right: 2rem;
            background-color: var(--primary);
            color: white;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            text-decoration: none;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
            transition: background-color 0.3s, transform 0.3s;
        }
        
        .back-to-top:hover {
            background-color: var(--primary-dark);
            transform: translateY(-5px);
        }
        
        @media (max-width: 768px) {
            .container {
                padding: 0 1rem;
            }
            
            h1 {
                font-size: 2rem;
            }
            
            .header-content {
                flex-direction: column;
                text-align: center;
                gap: 1rem;
            }
            
            .policy-section {
                padding: 1.5rem;
            }
            
            .contact-info {
                padding: 1.5rem;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    
                    <div class="logo-text">Vinn.AI</div>
                </div>
                <div class="header-titles">
                    <h1>Privacy Policy</h1>
                    <p class="effective-date">Effective Date: September 13, 2025</p>
                </div>
            </div>
        </div>
    </header>
    
    <div class="container">
        <section class="short-version">
            <h2><i class="fas fa-file-alt"></i> Short Version (Plain Language)</h2>
            <p>Your data belongs to you. We don't sell your personal information or documents. We only use your data to provide, secure, and improve Vinn.AI services, communicate with you, and comply with legal requirements. You can access, correct, export, or request deletion of your data anytime by contacting <a href="mailto:privacy@vinn.ai" class="contact-email">privacy@vinn.ai</a>.</p>
        </section>
        
        <div class="policy-content">
            <section class="policy-section">
                <h2><i class="fas fa-scroll"></i> 1. What This Policy Covers</h2>
                <p>This Privacy Policy explains how Vinn.AI ("we," "our," "us") collects, uses, shares, and protects your personal information when you use our websites, applications, APIs, and services. It also explains your rights and how you can exercise them.</p>
            </section>
            
            <section class="policy-section">
                <h2><i class="fas fa-database"></i> 2. Information We Collect</h2>
                <p><strong>Information you provide:</strong></p>
                <ul>
                    <li><span class="highlight">Account & contact details:</span> name, email, phone number, company, billing address.</li>
                    <li><span class="highlight">Profile data:</span> preferences, integrations, support requests.</li>
                    <li><span class="highlight">Uploaded content:</span> documents, images, PDFs, text, and metadata submitted for processing.</li>
                    <li><span class="highlight">Payment details:</span> billing info (processed securely via payment providers).</li>
                </ul>
                
                <p><strong>Information collected automatically:</strong></p>
                <ul>
                    <li><span class="highlight">Log data:</span> IP address, device, browser type, visited pages, timestamps, referrer.</li>
                    <li><span class="highlight">Usage data:</span> feature interactions, API calls, performance data.</li>
                    <li><span class="highlight">Cookies/trackers:</span> analytics, preferences, session, and marketing (see "Cookies" below).</li>
                </ul>
                
                <p><strong>Derived or aggregated data:</strong></p>
                <p>We may create anonymized insights (e.g., usage trends) that do not personally identify you.</p>
            </section>
            
            <section class="policy-section">
                <h2><i class="fas fa-cogs"></i> 3. How We Use Your Information</h2>
                <p>We use personal data to:</p>
                <ul>
                    <li>Provide and maintain services.</li>
                    <li>Process and deliver document extraction results.</li>
                    <li>Improve, test, and develop new features.</li>
                    <li>Communicate: account alerts, updates, support, marketing (with consent).</li>
                    <li>Protect systems: fraud detection, abuse prevention, security monitoring.</li>
                    <li>Comply with legal and regulatory requirements.</li>
                </ul>
            </section>
            
            <section class="policy-section">
                <h2><i class="fas fa-balance-scale"></i> 4. Legal Bases for Processing (Where Required)</h2>
                <ul>
                    <li><span class="highlight">Contractual necessity:</span> to deliver requested services.</li>
                    <li><span class="highlight">Consent:</span> where you've given consent (e.g., marketing).</li>
                    <li><span class="highlight">Legitimate interests:</span> improving services, ensuring security.</li>
                    <li><span class="highlight">Legal obligation:</span> compliance with laws/court orders.</li>
                </ul>
            </section>
            
            <section class="policy-section">
                <h2><i class="fas fa-file-upload"></i> 5. Uploaded Documents and Product Improvement</h2>
                <p>We process documents only to deliver results you request.</p>
                <p>We never sell uploaded files or extracted data.</p>
                <p>We may use anonymized/aggregated results to improve models and features.</p>
                <p>Data from integrations (e.g., Google Workspace APIs) is used only for that integration, not for general AI training.</p>
                <p>Enterprise customers can request agreements to guarantee their data is excluded from training.</p>
            </section>
            
            <section class="policy-section">
                <h2><i class="fas fa-share-alt"></i> 6. Sharing of Information</h2>
                <p>We share data only in limited cases:</p>
                <ul>
                    <li><span class="highlight">Vendors & service providers:</span> cloud hosting, payments, analytics, email delivery.</li>
                    <li><span class="highlight">Affiliates/subsidiaries:</span> to deliver centralized services.</li>
                    <li><span class="highlight">Legal compliance & safety:</span> to meet laws or protect rights/safety.</li>
                    <li><span class="highlight">Business transfers:</span> during mergers or acquisitions (with notice).</li>
                    <li><span class="highlight">With consent:</span> integrations you authorize (e.g., Salesforce, Slack).</li>
                </ul>
                <p>We require third parties to use data securely and never sell it.</p>
            </section>
            
            <section class="policy-section">
                <h2><i class="fas fa-cookie-bite"></i> 7. Cookies and Tracking Technologies</h2>
                <p>We use cookies and similar technologies to:</p>
                <ul>
                    <li>Maintain login sessions.</li>
                    <li>Remember preferences.</li>
                    <li>Measure usage and performance.</li>
                    <li>Deliver marketing (where legally permitted).</li>
                </ul>
                <p>You can control cookies via your browser or any consent banner we provide.</p>
            </section>
            
            <section class="policy-section">
                <h2><i class="fas fa-shield-alt"></i> 8. Security</h2>
                <p>We protect your data using:</p>
                <ul>
                    <li>TLS/HTTPS encrypted transfers and encryption at rest.</li>
                    <li>Role-based staff access with least-privilege controls.</li>
                    <li>Regular monitoring, penetration testing, and incident response.</li>
                </ul>
                <p>⚠️ <strong>No system is 100% secure.</strong> If a breach occurs, we will notify affected users and regulators as required.</p>
            </section>
            
            <section class="policy-section">
                <h2><i class="fas fa-trash-alt"></i> 9. Data Retention and Deletion</h2>
                <p>We retain personal data only as long as necessary for services, improvements, and legal obligations.</p>
                <p>Account data is deleted within ~30 days of closure (with up to 90 days in backups for recovery/compliance).</p>
                <p>You can request deletion/export at any time via <a href="mailto:privacy@vinn.ai" class="contact-email">privacy@vinn.ai</a>.</p>
            </section>
            
            <section class="policy-section">
                <h2><i class="fas fa-child"></i> 10. Children's Privacy</h2>
                <p>Vinn.AI is not directed at children. We do not knowingly collect data from minors under the age defined by local law (commonly 13). If such data is found, we will delete it immediately.</p>
            </section>
            
            <section class="policy-section">
                <h2><i class="fas fa-globe"></i> 11. International Transfers</h2>
                <p>Your data may be stored or processed in other countries to provide you with the best service. We ensure it is fully protected with strong safeguards, such as Standard Contractual Clauses and other legal measures, so your privacy and security remain our top priority.</p>
            </section>
            
            <section class="policy-section">
                <h2><i class="fas fa-user-check"></i> 12. Your Rights</h2>
                <p>Depending on your location, you may have the right to:</p>
                <ul>
                    <li>Access your personal data.</li>
                    <li>Correct inaccurate/incomplete data.</li>
                    <li>Request deletion ("right to be forgotten").</li>
                    <li>Export data in machine-readable format.</li>
                    <li>Restrict or object to processing.</li>
                    <li>Withdraw consent (where consent is the basis for processing).</li>
                </ul>
                <p><strong>Requests:</strong> <a href="mailto:privacy@vinn.ai" class="contact-email">privacy@vinn.ai</a> (we may verify identity before fulfilling).</p>
            </section>
            
            <section class="policy-section">
                <h2><i class="fas fa-bullhorn"></i> 13. Marketing and Communication</h2>
                <p>You may opt out of marketing anytime using the unsubscribe link or by contacting us.</p>
                <p>Service and security-related messages will still be sent.</p>
            </section>
            
            <section class="policy-section">
                <h2><i class="fas fa-link"></i> 14. Third-Party Links & Integrations</h2>
                <p>To provide you with enhanced features, we may connect with trusted third-party tools. Your privacy is our responsibility — we will never share your data with these partners unless you explicitly approve it. You remain in full control of what information is shared and when.</p>
            </section>
            
            <section class="policy-section">
                <h2><i class="fas fa-handshake"></i> 15. Business Transfers</h2>
                <p>If Vinn.AI undergoes a merger, acquisition, or asset sale, your personal data may transfer as part of that process, subject to the same protections outlined here.</p>
            </section>
            
            <section class="policy-section">
                <h2><i class="fas fa-sync-alt"></i> 16. Policy Updates</h2>
                <p>We may update this Privacy Policy for legal, technical, or business reasons. Material changes will be communicated (e.g., via email or product notice). Continued use after updates means you accept the revised policy.</p>
            </section>
        </div>
        
        <section class="contact-info">
            <h2><i class="fas fa-envelope"></i> Contact Us</h2>
            <p>If you have questions or requests regarding your personal data, contact:</p>
            <p>Email: <a href="mailto:privacy@vinn.ai" class="contact-email">privacy@vinn.ai</a></p>
            <p>Support: <a href="mailto:support@vinn.ai" class="contact-email">support@vinn.ai</a></p>
            <p>We'll respond within applicable legal timeframes (typically 30 days).</p>
        </section>
    </div>
    
    <footer>
        <div class="container">
            <p>© 2025 Vinn.AI. All rights reserved.</p>
        </div>
    </footer>
    
    <a href="#" class="back-to-top">
        <i class="fas fa-arrow-up"></i>
    </a>

    <script>
        // Back to top button functionality
        const backToTopButton = document.querySelector('.back-to-top');
        
        window.addEventListener('scroll', () => {
            if (window.pageYOffset > 300) {
                backToTopButton.style.display = 'flex';
            } else {
                backToTopButton.style.display = 'none';
            }
        });
        
        backToTopButton.addEventListener('click', (e) => {
            e.preventDefault();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        });
    </script>
</body>
</html>   
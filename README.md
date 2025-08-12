<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ezyli Pricing Policy - August 2025</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', sans-serif;
            line-height: 1.6;
            color: #1f2937;
            background: linear-gradient(135deg, #f8fafc 0%, #e2e8f0 100%);
            min-height: 100vh;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            min-height: 100vh;
            box-shadow: 0 0 30px rgba(0,0,0,0.1);
        }
        
        .header {
            background: linear-gradient(135deg, #1e293b 0%, #334155 100%);
            color: white;
            padding: 2rem;
            text-align: center;
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .language-selector {
            position: absolute;
            top: 1rem;
            right: 1rem;
            display: flex;
            gap: 0.5rem;
        }
        
        .lang-btn {
            padding: 0.5rem 1rem;
            border: 2px solid rgba(255,255,255,0.3);
            background: transparent;
            color: white;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 0.9rem;
            font-weight: 500;
        }
        
        .lang-btn.active {
            background: white;
            color: #1e293b;
            border-color: white;
        }
        
        .lang-btn:hover {
            background: rgba(255,255,255,0.1);
        }
        
        .lang-btn.active:hover {
            background: white;
        }
        
        .header h1 {
            font-size: clamp(1.8rem, 5vw, 2.5rem);
            font-weight: 700;
            margin-bottom: 0.5rem;
        }
        
        .header .subtitle {
            font-size: clamp(1rem, 3vw, 1.2rem);
            opacity: 0.9;
            margin-bottom: 1rem;
        }
        
        .header .description {
            font-size: clamp(0.9rem, 2.5vw, 1rem);
            opacity: 0.8;
            max-width: 600px;
            margin: 0 auto;
        }
        
        .content {
            padding: 1.5rem;
        }
        
        @media (min-width: 768px) {
            .content {
                padding: 2.5rem;
            }
        }
        
        .section {
            margin-bottom: 3rem;
        }
        
        .section-title {
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
            color: white;
            padding: 1.5rem;
            margin: 0 -1.5rem 2rem -1.5rem;
            font-size: clamp(1.3rem, 4vw, 1.8rem);
            font-weight: 600;
            border-radius: 0;
        }
        
        @media (min-width: 768px) {
            .section-title {
                margin: 0 -2.5rem 2rem -2.5rem;
                padding: 1.5rem 2.5rem;
            }
        }
        
        .subsection-title {
            color: #0f172a;
            font-size: clamp(1.1rem, 3vw, 1.4rem);
            font-weight: 600;
            margin: 2rem 0 1rem 0;
            padding-bottom: 0.5rem;
            border-bottom: 3px solid #e2e8f0;
        }
        
        .subsubsection-title {
            color: #475569;
            font-size: clamp(1rem, 2.5vw, 1.2rem);
            font-weight: 600;
            margin: 1.5rem 0 0.8rem 0;
        }
        
        .highlight-box {
            background: linear-gradient(135deg, #fef3c7 0%, #fde68a 100%);
            border-left: 5px solid #d97706;
            padding: 1.5rem;
            margin: 1.5rem 0;
            border-radius: 0 8px 8px 0;
            box-shadow: 0 4px 12px rgba(217, 119, 6, 0.15);
        }
        
        .info-box {
            background: linear-gradient(135deg, #dbeafe 0%, #bfdbfe 100%);
            border-left: 5px solid #2563eb;
            padding: 1.5rem;
            margin: 1.5rem 0;
            border-radius: 0 8px 8px 0;
            box-shadow: 0 4px 12px rgba(37, 99, 235, 0.15);
        }
        
        .warning-box {
            background: linear-gradient(135deg, #fee2e2 0%, #fecaca 100%);
            border-left: 5px solid #dc2626;
            padding: 1.5rem;
            margin: 1.5rem 0;
            border-radius: 0 8px 8px 0;
            box-shadow: 0 4px 12px rgba(220, 38, 38, 0.15);
        }
        
        .example-box {
            background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 100%);
            border-left: 5px solid #0891b2;
            padding: 1.5rem;
            margin: 1.5rem 0;
            border-radius: 0 12px 12px 0;
            box-shadow: 0 6px 16px rgba(8, 145, 178, 0.15);
        }
        
        .example-title {
            color: #0e7490;
            font-weight: 700;
            font-size: clamp(1rem, 2.5vw, 1.2rem);
            margin-bottom: 1rem;
        }
        
        .visual-section {
            background: linear-gradient(135deg, #f0fdf4 0%, #dcfce7 100%);
            border: 2px solid #16a34a;
            border-radius: 12px;
            padding: 1.5rem;
            margin: 1.5rem 0;
        }
        
        .visual-title {
            color: #14532d;
            font-weight: 600;
            font-size: clamp(0.95rem, 2.5vw, 1.1rem);
            margin-bottom: 1rem;
        }
        
        .payment-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 1rem;
            margin: 1.5rem 0;
        }
        
        @media (min-width: 768px) {
            .payment-grid {
                grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
                gap: 1.5rem;
            }
        }
        
        .payment-card {
            background: #fafafa;
            border: 2px solid #e2e8f0;
            border-radius: 12px;
            padding: 1.5rem;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
            transition: all 0.3s ease;
        }
        
        .payment-card:hover {
            border-color: #0f172a;
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(15, 23, 42, 0.15);
            background: white;
        }
        
        .payment-card h4 {
            color: #0f172a;
            margin: 0 0 0.8rem 0;
            font-size: clamp(1rem, 2.5vw, 1.1rem);
            font-weight: 600;
        }
        
        .commission-example {
            background: #f8fafc;
            border: 2px solid #e2e8f0;
            border-radius: 8px;
            padding: 1rem;
            margin: 1rem 0;
            font-family: 'Monaco', 'Menlo', monospace;
            font-size: clamp(0.8rem, 2vw, 0.9rem);
            color: #374151;
            white-space: pre-wrap;
            overflow-x: auto;
        }
        
        .step-list {
            counter-reset: step-counter;
            list-style: none;
            padding: 0;
        }
        
        .step-list li {
            counter-increment: step-counter;
            margin: 1rem 0;
            padding: 1rem;
            background: white;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
            position: relative;
            padding-left: 3.5rem;
            border-left: 3px solid #e2e8f0;
        }
        
        .step-list li::before {
            content: counter(step-counter);
            position: absolute;
            left: 1rem;
            top: 1rem;
            background: #0f172a;
            color: white;
            width: 2rem;
            height: 2rem;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 600;
            font-size: 0.9rem;
        }
        
        .process-flow {
            background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 100%);
            border: 2px solid #0891b2;
            border-radius: 12px;
            padding: 1.5rem;
            margin: 1.5rem 0;
        }
        
        .table-container {
            overflow-x: auto;
            margin: 1.5rem 0;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
        }
        
        table {
            width: 100%;
            border-collapse: collapse;
            background: white;
            min-width: 600px;
        }
        
        th {
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
            color: white;
            padding: 1rem;
            text-align: left;
            font-weight: 600;
            font-size: clamp(0.9rem, 2vw, 1rem);
        }
        
        td {
            padding: 1rem;
            border-bottom: 1px solid #e5e7eb;
            color: #374151;
            font-size: clamp(0.85rem, 2vw, 0.95rem);
        }
        
        tr:hover {
            background: #f9fafb;
        }
        
        ul, ol {
            margin: 1rem 0;
            padding-left: 1.5rem;
        }
        
        li {
            margin: 0.5rem 0;
            color: #4b5563;
        }
        
        strong {
            color: #0f172a;
            font-weight: 600;
        }
        
        .emphasis {
            background: linear-gradient(120deg, #d97706 0%, #ea580c 100%);
            color: white;
            padding: 0.2rem 0.5rem;
            border-radius: 4px;
            font-weight: 600;
        }
        
        .footer {
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
            color: white;
            text-align: center;
            padding: 2rem;
            margin-top: 2rem;
        }

        .checkmark {
            color: #16a34a;
            font-weight: bold;
        }

        .crossmark {
            color: #dc2626;
            font-weight: bold;
        }
        
        p {
            margin: 1rem 0;
            text-align: justify;
        }
        
        .collapse-trigger {
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 0.5rem;
            padding: 0.5rem 0;
            border-bottom: 2px solid #e2e8f0;
            margin-bottom: 1rem;
        }
        
        .collapse-trigger::after {
            content: '▼';
            transition: transform 0.3s ease;
            font-size: 0.8rem;
        }
        
        .collapse-trigger.collapsed::after {
            transform: rotate(-90deg);
        }
        
        .collapsible-content {
            transition: all 0.3s ease;
            overflow: hidden;
        }
        
        .collapsible-content.collapsed {
            max-height: 0;
            margin: 0;
            padding: 0;
            opacity: 0;
        }
        
        @media (max-width: 767px) {
            .header {
                padding: 1.5rem 1rem;
            }
            
            .language-selector {
                position: static;
                justify-content: center;
                margin-bottom: 1rem;
            }
            
            .content {
                padding: 1rem;
            }
            
            .section-title {
                margin: 0 -1rem 1.5rem -1rem;
                padding: 1rem;
            }
            
            .commission-example {
                font-size: 0.75rem;
                padding: 0.8rem;
            }
            
            .step-list li {
                padding-left: 3rem;
            }
            
            .step-list li::before {
                width: 1.5rem;
                height: 1.5rem;
                font-size: 0.8rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <div class="language-selector">
                <button class="lang-btn active" onclick="switchLanguage('en')" id="btn-en">English</button>
                <button class="lang-btn" onclick="switchLanguage('fr')" id="btn-fr">Français</button>
            </div>
            <h1 id="main-title">Ezyli Pricing Policy and Display</h1>
            <div class="subtitle" id="main-subtitle">August 2025</div>
            <div class="description" id="main-description">
                Ezyli is committed to providing transparent and fair pricing for all our services. Below is a detailed overview of our pricing policy and how it is displayed to users.
            </div>
        </div>
        
        <div class="content" id="main-content">
            <!-- Content will be populated by JavaScript -->
        </div>

        <div class="footer">
            <p><strong id="footer-title">Ezyli Pricing Policy and Display - August 2025</strong></p>
            <p id="footer-copyright">© 2025 Ezyli. All rights reserved.</p>
        </div>
    </div>

    <script>
        const content = {
            en: {
                mainTitle: "Ezyli Pricing Policy and Display",
                mainSubtitle: "August 2025",
                mainDescription: "Ezyli is committed to providing transparent and fair pricing for all our services. Below is a detailed overview of our pricing policy and how it is displayed to users.",
                footerTitle: "Ezyli Pricing Policy and Display - August 2025",
                footerCopyright: "© 2025 Ezyli. All rights reserved.",
                sections: [
                    {
                        title: "Platform Base Pricing Model - User Price Configuration and Control",
                        content: `
                            <p>At the start, one pillar of our platform is to allow users to choose their price.</p>
                            
                            <ol class="step-list">
                                <li><strong>Driver Price Configuration:</strong> The driver is able to configure within an interval the prices they want to offer for their services except for taxis (the system will compute the price for the taxi service).
                                    <div class="highlight-box">
                                        <strong>Examples:</strong><br>
                                        • A driver can set a price of 15 XAF in a range of 10 XAF to 20 XAF per km for the drop-off service<br>
                                        • Set 50 XAF in a range of 30 XAF to 60 XAF per minute for ride service
                                    </div>
                                </li>
                                
                                <li><strong>Service Request Processing:</strong> When a client makes a request for a service, depending on the service type, we have different procedures:
                                    <div class="payment-grid">
                                        <div class="payment-card">
                                            <h4>Taxi Services</h4>
                                            <p>The system computes the price based on:</p>
                                            <ul>
                                                <li>Average price of drivers</li>
                                                <li>Government regulations</li>
                                                <li>Distance and time of day</li>
                                                <li>Company commission</li>
                                                <li>Taxes if applicable</li>
                                            </ul>
                                        </div>
                                        <div class="payment-card">
                                            <h4>Other Services</h4>
                                            <p>The system proposes to the client the different prices of drivers that are in the range configured by the driver, depending on whether the driver is VIP or CLASSIC.</p>
                                        </div>
                                    </div>
                                </li>
                                
                                <li><strong>Client Price Selection:</strong> The client is able to change this price and propose their own price to the driver for taxi cases. For other services, the client can choose among the prices proposed by different drivers for the service requested.</li>
                                
                                <li><strong>Driver Response:</strong> The driver receives client requests (if they decide to manually review them, but if it's automatic, the system will make the best choice for them) and can accept or reject the client's proposed price for the service.</li>
                            </ol>
                        `
                    },
                    {
                        title: "Pricing Model August 2025 - Version 1.0",
                        content: `
                            <h3 class="subsection-title">Pricing Model Overview</h3>
                            <p>The pricing model is designed to be flexible and user-friendly, allowing both drivers and clients to have control over the pricing of services while allowing the platform to adapt to market needs and be efficient. The following outlines the key components of our pricing model as of August 2025:</p>
                            
                            <ol>
                                <li>Drivers still have the ability to set their own prices within a specified range for each service type, as described above.</li>
                                <li>The system will continue to compute prices for taxi services based on average driver prices, government regulations, distance, and time of day.</li>
                                <li><strong>Client Prices:</strong>
                                    <div class="warning-box">
                                        <strong>Important Changes:</strong><br>
                                        • <span class="emphasis">For taxis</span>: The client doesn't have the ability to propose their own price. The system will always propose a price based on the factors mentioned above, and the proposition feature will be removed or disabled.<br>
                                        • <span class="emphasis">For other services</span>: The client can still choose from the prices set by drivers within their specified ranges.
                                    </div>
                                </li>
                                <li>The driver still has the option to choose to manually review client requests or allow the system to automatically select the best option based on the client's proposed price and the driver's configured price range.</li>
                            </ol>
                        `
                    },
                    {
                        title: "Payment Methods, Commission and Display",
                        content: `
                            <p>This section outlines how the client can make payments for different services, what they are going to pay, how the commission is calculated and displayed to the driver, and how the client can see the price they are going to pay before confirming the service request.</p>

                            <h3 class="subsection-title">1. Payment Methods</h3>
                            <p>Ezyli offers multiple payment methods to ensure convenience for our users. Clients can choose to pay via:</p>
                            
                            <div class="payment-grid">
                                <div class="payment-card">
                                    <h4>CASH</h4>
                                    <p>This is the most common method of payment in countries like Cameroon. Clients can pay the driver directly in cash at the end of the service.</p>
                                </div>
                                <div class="payment-card">
                                    <h4>EzyCoin</h4>
                                    <p>EzyCoin is our platform's digital currency. Clients can purchase EzyCoins through the app and use them to pay for services. This method provides a seamless and cashless transaction experience and helps to avoid change issues with cash payments.</p>
                                    <div class="info-box">
                                        <strong>Note:</strong> By default, each user has a wallet in our platform to store their EzyCoins. They can top up their wallet using mobile money and payout this wallet to mobile money.
                                    </div>
                                </div>
                                <div class="payment-card">
                                    <h4>Mobile Money and Other Payment</h4>
                                    <p>The client can also specify that they would like to pay via mobile money or other payment methods. In this case, at the end of the service, the client will be prompted to choose their preferred payment method from the available options. But for now, it's considered as CASH payment: the client and the driver will manage the payment outside the platform.</p>
                                </div>
                            </div>

                            <h3 class="subsection-title">2. Commission Structure</h3>
                            <p>Ezyli charges a commission on each transaction to support platform maintenance and development. The commission structure is as follows:</p>

                            <div class="table-container">
                                <table>
                                    <thead>
                                        <tr>
                                            <th>Payment Method</th>
                                            <th>Commission Structure</th>
                                            <th>Driver Receives</th>
                                        </tr>
                                    </thead>
                                    <tbody>
                                        <tr>
                                            <td><strong>CASH Payments</strong></td>
                                            <td>Commission percentage as mentioned in Ezyli Terms of Service applied to total fare</td>
                                            <td>Credit in EzyCoin for commission amount + collects whole amount in cash from client</td>
                                        </tr>
                                        <tr>
                                            <td><strong>EzyCoin Payments</strong></td>
                                            <td>Same commission percentage applied to total fare</td>
                                            <td>Total fare minus commission directly in EzyCoin in wallet</td>
                                        </tr>
                                        <tr>
                                            <td><strong>Mobile Money & Other</strong></td>
                                            <td>Same as CASH payments</td>
                                            <td>Credit in EzyCoin for commission amount + collects whole amount via mobile money</td>
                                        </tr>
                                    </tbody>
                                </table>
                            </div>

                            <div class="example-box">
                                <div class="example-title">Commission Examples:</div>
                                <div class="commission-example"><strong>CASH Payment Example:</strong>
Total fare: 1000 XAF | Platform commission: 10%
→ Driver must have 100 EzyCoin credited as commission
→ Driver collects 1000 XAF in cash from client</div>
                                <div class="commission-example"><strong>EzyCoin Payment Example:</strong>
Total fare: 1000 XAF | Platform commission: 10%
→ Driver receives 900 EzyCoin in wallet</div>
                            </div>

                            <h3 class="subsection-title">3. Price Display</h3>
                            <p>To ensure transparency, the pricing details will be clearly displayed to both drivers and clients at various stages of the service request process:</p>

                            <h4 class="subsubsection-title">What the Client Sees</h4>
                            <div class="visual-section">
                                <div class="visual-title">Client Price Display</div>
                                <p>The client will always see only <span class="emphasis">the total price</span> they are going to pay before confirming the service request. This can include:</p>
                                <ul>
                                    <li>The base fare calculated based on distance and time</li>
                                    <li>Any applicable taxes or fees</li>
                                    <li>The platform commission (if applicable)</li>
                                    <li>The final total amount to be paid</li>
                                    <li>The fleet commission (if applicable)</li>
                                </ul>
                            </div>

                            <h4 class="subsubsection-title">What the Driver Sees</h4>

                            <div class="visual-section">
                                <div class="visual-title">1. New Request / Service Demand / Service Subscription</div>
                                <p>When a driver receives a new request for a service, they will see:</p>
                                <ul>
                                    <li><span class="checkmark">✓</span> Pickup and drop-off locations</li>
                                    <li><span class="checkmark">✓</span> Service type</li>
                                    <li><span class="checkmark">✓</span> Distance</li>
                                    <li><span class="checkmark">✓</span> Time of day</li>
                                    <li><span class="crossmark">✗</span> <strong>Price will NOT be displayed</strong> (they can be sure the price is within their configuration)</li>
                                </ul>
                            </div>

                            <div class="visual-section">
                                <div class="visual-title">2. Drop Off the Client</div>
                                <p>At the end of the trip, the driver will see the total fare calculated by the system whether the client paid in cash or EzyCoin. This helps the driver to not be confused about the payment and know that when it's a cash payment, they will have to collect the total fare in cash from the client.</p>
                            </div>

                            <div class="visual-section">
                                <div class="visual-title">3. Earnings of the Day</div>
                                <p>At any time, in the work page, the driver can see on the top of the screen the total earnings of the day. This includes:</p>
                                <ul>
                                    <li>The EzyCoin earned from completed services</li>
                                    <li>The earning part when the driver is paid in cash, which is the total fare minus the commission collected in EzyCoin by the platform as credit in the driver's wallet</li>
                                </ul>
                            </div>

                            <div class="visual-section">
                                <div class="visual-title">4. Earnings History</div>
                                <p>In the earnings history page, the driver can see a detailed breakdown of all completed services, including:</p>
                                <ul>
                                    <li>The date and time of the service</li>
                                    <li>The service type</li>
                                    <li>The pickup and drop-off locations</li>
                                    <li>The total fare</li>
                                    <li>The commission amount credited in EzyCoin</li>
                                    <li>The net earnings after commission</li>
                                    <li>The payment method used (CASH, EzyCoin, or Mobile Money)</li>
                                    <li>The fleet commission (if applicable)</li>
                                    <li>All relevant fees and charges</li>
                                </ul>
                                <div class="info-box">
                                    This will be available as a report that the driver can download in PDF format. The official fees and charges will be available in the Ezyli Terms of Service (available on the Ezyli website and the app at subscription).
                                </div>
                            </div>
                        `
                    },
                    {
                        title: "Cash Payment Challenge and Intelligent Solution",
                        content: `
                            <h3 class="subsection-title">Problem Identified</h3>
                            <p>With <strong>cash payments</strong>, there is a recurring risk that creates tension and service disruption. The objective is to <strong>preserve price confidentiality before the trip</strong> to avoid psychological bias, while ensuring that <strong>cash transactions proceed smoothly</strong>.</p>
                            
                            <div class="warning-box">
                                <strong>Concrete Example:</strong><br>
                                • Trip price: <strong>300 XAF</strong><br>
                                • Client pays with a <strong>500 XAF bill</strong><br>
                                • Driver doesn't have 200 XAF in change<br><br>
                                
                                <strong>Consequences:</strong><br>
                                • Tension between client and driver<br>
                                • Time loss or client dissatisfaction<br>
                                • Driver potentially forced to refuse the trip if known in advance
                            </div>

                            <h3 class="subsection-title">Ezyli Smart Cash Payment Solution</h3>

                            <h4 class="subsubsection-title">1. Client Side - Validation Before Sending to Driver</h4>
                            
                            <div class="visual-section">
                                <div class="visual-title">Step 1: Exact Payment Confirmation</div>
                                <div class="commission-example">"For a smooth experience, do you have exactly the trip amount? 
(For example: 300 XAF exact, rounded to avoid 50 XAF coins)"</div>
                                
                                <p><strong>If client answers "Yes":</strong></p>
                                <ul>
                                    <li>Send request to driver <strong>without displaying the price</strong></li>
                                    <li>No change issues will arise</li>
                                </ul>
                            </div>

                            <div class="visual-section">
                                <div class="visual-title">Step 2: If Client Answers "No"</div>
                                <p>We gently ask for the amount they have:</p>
                                <div class="commission-example">"Okay. What amount do you have for payment?"</div>
                                
                                <p>Then, we propose a psychologically advantageous solution:</p>
                                <div class="commission-example">"If your driver doesn't have exact change, Ezyli can immediately 
reimburse you the difference in EzyCoin, our credit usable for 
your next trips. It's simple, secure, and you lose nothing."

Perceived advantages:
• No conflict with the driver
• Credit immediately usable
• Smooth transaction experience</div>
                            </div>

                            <div class="visual-section">
                                <div class="visual-title">Step 3: If Client Absolutely Wants Cash Change</div>
                                <p>We send the request only to a driver having <strong>sufficient EzyCoin credit</strong> to cover the difference.</p>
                                <div class="commission-example">"New client - Poste Centrale → ENSP - Cash payment - Change to provide: 200 XAF"

Driver can refuse if impossible.</div>
                            </div>

                            <h4 class="subsubsection-title">2. Driver Side - Acceptance and Execution</h4>
                            
                            <div class="payment-grid">
                                <div class="payment-card">
                                    <h4>Exact Payment</h4>
                                    <p>Nothing to prepare, driver collects the sum upon arrival.</p>
                                </div>
                                <div class="payment-card">
                                    <h4>EzyCoin Reimbursement</h4>
                                    <p>App automatically transfers the difference from driver's EzyCoin account to client's at trip end. Driver keeps all received cash.</p>
                                </div>
                                <div class="payment-card">
                                    <h4>Cash Reimbursement</h4>
                                    <p>Driver knows in advance the change amount to prepare. Accepts or refuses based on capabilities.</p>
                                </div>
                            </div>

                            <h3 class="subsection-title">Concrete Examples</h3>

                            <div class="example-box">
                                <div class="example-title">Case 1 - Client with Exact Amount</div>
                                <div class="process-flow">
                                    <ol class="step-list">
                                        <li>Calculated price: 300 XAF</li>
                                        <li>Client indicates "Yes, I have exactly 300 XAF"</li>
                                        <li>Request sent to driver, price not displayed</li>
                                        <li>Arrival → driver collects 300 XAF → End</li>
                                    </ol>
                                </div>
                            </div>

                            <div class="example-box">
                                <div class="example-title">Case 2 - Client Without Exact Amount, Accepts EzyCoin</div>
                                <div class="process-flow">
                                    <ol class="step-list">
                                        <li>Calculated price: 300 XAF. Client has 500 XAF</li>
                                        <li>Client accepts EzyCoin reimbursement</li>
                                        <li>Driver receives request without change amount to provide</li>
                                        <li>Upon arrival → driver takes 500 XAF cash</li>
                                        <li>App credits 200 XAF in EzyCoin to client</li>
                                    </ol>
                                </div>
                            </div>

                            <div class="example-box">
                                <div class="example-title">Case 3 - Client Wants Cash Reimbursement</div>
                                <div class="process-flow">
                                    <ol class="step-list">
                                        <li>Calculated price: 300 XAF. Client has 500 XAF</li>
                                        <li>Client refuses EzyCoin, wants cash</li>
                                        <li>Request sent to drivers with info: "Change 200 XAF"</li>
                                        <li>A driver with change accepts</li>
                                        <li>Arrival → change provided → End</li>
                                    </ol>
                                </div>
                            </div>

                            <h3 class="subsection-title">Competitive Advantages</h3>
                            <div class="highlight-box">
                                <strong>Benefits Over Traditional Platforms (Uber, Bolt, etc.):</strong><br>
                                • <strong>Proactive Problem Prevention:</strong> Identifies and resolves change issues before they occur<br>
                                • <strong>Price Confidentiality Preserved:</strong> Drivers remain unbiased during trip acceptance<br>
                                • <strong>Psychological Optimization:</strong> EzyCoin option presented as advantageous rather than limitation<br>
                                • <strong>Digital Economy Integration:</strong> EzyCoin change creates platform loyalty and ecosystem growth<br>
                                • <strong>Driver Empowerment:</strong> Clear change requirements help drivers make informed decisions<br>
                                • <strong>Conflict Elimination:</strong> No surprise situations that damage user experience<br>
                                • <strong>Market Adaptation:</strong> Specifically designed for cash-heavy markets like Cameroon
                            </div>
                        `
                    },
                    {
                        title: "Examples",
                        content: `
                            <p>Let's see what the price display will be for a driver and a client in real examples depending on the payment method used.</p>

                            <div class="example-box">
                                <div class="example-title">Example 1: CASH Payment for a Taxi Service</div>
                                <div class="process-flow">
                                    <strong>Scenario Setup:</strong>
                                    <ul>
                                        <li>A driver has already set price configurations and chooses manual review of client requests</li>
                                        <li>The client requests a taxi service from Poste Centrale to Polytech</li>
                                        <li>The system computes the price and the client has to pay 400 XAF (includes all fees and charges) and can't change it</li>
                                        <li>The client chooses to pay in CASH</li>
                                    </ul>
                                    
                                    <strong>Process Flow:</strong>
                                    <ol class="step-list">
                                        <li>Driver accepts the request and drops off the client at Polytech without seeing the price</li>
                                        <li>At the end of the trip, the driver sees that the total fare is 400 XAF</li>
                                        <li>The driver collects 400 XAF in cash from the client</li>
                                        <li>The platform applies a commission of 10% (40 XAF) and credits the driver's wallet with 40 EzyCoin as commission</li>
                                        <li>The driver's earnings for this trip are 360 XAF in cash (400 XAF - 40 XAF commission)</li>
                                        <li>The driver can view the details of this trip in the earnings history section</li>
                                        <li>The driver can see that the total earnings of the day are updated to reflect this trip: plus 360 XAF in cash</li>
                                    </ol>
                                </div>
                            </div>

                            <div class="example-box">
                                <div class="example-title">Example 2: EzyCoin Payment for Intercity Service</div>
                                <div class="process-flow">
                                    <strong>Scenario Setup:</strong>
                                    <ul>
                                        <li>A driver has set a price of 3000 XAF for an intercity service from Douala to Yaoundé</li>
                                        <li>The client requests the service and the system shows a list of drivers with their prices</li>
                                        <li>The client chooses the driver with a price of 3000 XAF and selects to pay with EzyCoin</li>
                                    </ul>
                                    
                                    <strong>Process Flow:</strong>
                                    <ol class="step-list">
                                        <li>The driver sees the request without the price (because they already set the prices) and accepts the request</li>
                                        <li>At the end of the trip, the driver sees that the total fare is 3000 XAF</li>
                                        <li>The driver receives 2700 EzyCoin in their wallet after the platform applies a commission of 10% (300 XAF)</li>
                                        <li>The driver's earnings for this trip are 2700 EzyCoin</li>
                                        <li>The driver can view the details of this trip in the earnings history section</li>
                                        <li>The driver can see that the total earnings of the day are updated to reflect this trip: plus 2700 EzyCoin in their wallet</li>
                                    </ol>
                                </div>
                            </div>
                        `
                    }
                ]
            },
            fr: {
                mainTitle: "Politique de Tarification et d'Affichage Ezyli",
                mainSubtitle: "Août 2025",
                mainDescription: "Ezyli s'engage à fournir une tarification transparente et équitable pour tous nos services. Voici un aperçu détaillé de notre politique de tarification et de la façon dont elle est affichée aux utilisateurs.",
                footerTitle: "Politique de Tarification et d'Affichage Ezyli - Août 2025",
                footerCopyright: "© 2025 Ezyli. Tous droits réservés.",
                sections: [
                    {
                        title: "Modèle de Tarification de Base de la Plateforme - Configuration et Contrôle des Prix par l'Utilisateur",
                        content: `
                            <p>Au départ, l'un des piliers de notre plateforme est de permettre aux utilisateurs de choisir leur prix.</p>
                            
                            <ol class="step-list">
                                <li><strong>Configuration des prix du conducteur :</strong> Le conducteur est capable de configurer dans un intervalle les prix qu'il souhaite offrir pour ses services, à l'exception des taxis (le système calculera le prix pour le service de taxi).
                                    <div class="highlight-box">
                                        <strong>Exemples :</strong><br>
                                        • Un conducteur peut fixer un prix de 15 XAF dans une fourchette de 10 XAF à 20 XAF par km pour le service de dépose<br>
                                        • Fixer 50 XAF dans une fourchette de 30 XAF à 60 XAF par minute pour le service de course
                                    </div>
                                </li>
                                
                                <li><strong>Traitement des demandes de service :</strong> Lorsqu'un client fait une demande de service, selon le type de service, nous avons différentes procédures :
                                    <div class="payment-grid">
                                        <div class="payment-card">
                                            <h4>Services de Taxi</h4>
                                            <p>Le système calcule le prix basé sur :</p>
                                            <ul>
                                                <li>Prix moyen des conducteurs</li>
                                                <li>Réglementations gouvernementales</li>
                                                <li>Distance et heure de la journée</li>
                                                <li>Commission de l'entreprise</li>
                                                <li>Taxes si applicables</li>
                                            </ul>
                                        </div>
                                        <div class="payment-card">
                                            <h4>Autres Services</h4>
                                            <p>Le système propose au client les différents prix des conducteurs qui sont dans la fourchette configurée par le conducteur, selon que le conducteur soit VIP ou CLASSIC.</p>
                                        </div>
                                    </div>
                                </li>
                                
                                <li><strong>Sélection de prix par le client :</strong> Le client peut changer ce prix et proposer son propre prix au conducteur pour les cas de taxi. Pour les autres services, le client peut choisir parmi les prix proposés par différents conducteurs pour le service demandé.</li>
                                
                                <li><strong>Réponse du conducteur :</strong> Le conducteur reçoit les demandes des clients (s'il décide de les examiner manuellement, mais si c'est automatique, le système fera le meilleur choix pour lui) et peut accepter ou rejeter le prix proposé par le client pour le service.</li>
                            </ol>
                        `
                    },
                    {
                        title: "Modèle de Tarification Août 2025 - Version 1.0",
                        content: `
                            <h3 class="subsection-title">Aperçu du Modèle de Tarification</h3>
                            <p>Le modèle de tarification est conçu pour être flexible et convivial, permettant aux conducteurs et aux clients d'avoir un contrôle sur la tarification des services tout en permettant à la plateforme de s'adapter aux besoins du marché et d'être efficace. Ce qui suit décrit les composants clés de notre modèle de tarification à partir d'août 2025 :</p>
                            
                            <ol>
                                <li>Les conducteurs ont toujours la possibilité de fixer leurs propres prix dans une fourchette spécifiée pour chaque type de service, comme décrit ci-dessus.</li>
                                <li>Le système continuera à calculer les prix pour les services de taxi basés sur les prix moyens des conducteurs, les réglementations gouvernementales, la distance et l'heure de la journée.</li>
                                <li><strong>Prix Clients :</strong>
                                    <div class="warning-box">
                                        <strong>Changements Importants :</strong><br>
                                        • <span class="emphasis">Pour les taxis</span> : Le client n'a pas la possibilité de proposer son propre prix. Le système proposera toujours un prix basé sur les facteurs mentionnés ci-dessus, et la fonctionnalité de proposition sera supprimée ou désactivée.<br>
                                        • <span class="emphasis">Pour les autres services</span> : Le client peut toujours choisir parmi les prix fixés par les conducteurs dans leurs fourchettes spécifiées.
                                    </div>
                                </li>
                                <li>Le conducteur a toujours l'option de choisir d'examiner manuellement les demandes des clients ou de permettre au système de sélectionner automatiquement la meilleure option basée sur le prix proposé par le client et la fourchette de prix configurée du conducteur.</li>
                            </ol>
                        `
                    },
                    {
                        title: "Méthodes de Paiement, Commission et Affichage",
                        content: `
                            <p>Cette section décrit comment le client peut effectuer des paiements pour différents services, ce qu'il va payer, comment la commission est calculée et affichée au conducteur, et comment le client peut voir le prix qu'il va payer avant de confirmer la demande de service.</p>

                            <h3 class="subsection-title">1. Méthodes de Paiement</h3>
                            <p>Ezyli offre plusieurs méthodes de paiement pour assurer la commodité de nos utilisateurs. Les clients peuvent choisir de payer via :</p>
                            
                            <div class="payment-grid">
                                <div class="payment-card">
                                    <h4>ESPÈCES</h4>
                                    <p>C'est la méthode de paiement la plus courante dans des pays comme le Cameroun. Les clients peuvent payer le conducteur directement en espèces à la fin du service.</p>
                                </div>
                                <div class="payment-card">
                                    <h4>EzyCoin</h4>
                                    <p>EzyCoin est la monnaie numérique de notre plateforme. Les clients peuvent acheter des EzyCoins via l'application et les utiliser pour payer les services. Cette méthode offre une expérience de transaction transparente et sans espèces et aide à éviter les problèmes de monnaie avec les paiements en espèces.</p>
                                    <div class="info-box">
                                        <strong>Note :</strong> Par défaut, chaque utilisateur a un portefeuille dans notre plateforme pour stocker ses EzyCoins. Ils peuvent recharger leur portefeuille en utilisant le mobile money et retirer de ce portefeuille vers le mobile money.
                                    </div>
                                </div>
                                <div class="payment-card">
                                    <h4>Mobile Money et Autres Paiements</h4>
                                    <p>Le client peut également spécifier qu'il souhaite payer via mobile money ou d'autres méthodes de paiement. Dans ce cas, à la fin du service, le client sera invité à choisir sa méthode de paiement préférée parmi les options disponibles. Mais pour l'instant, c'est considéré comme un paiement ESPÈCES : le client et le conducteur géreront le paiement en dehors de la plateforme.</p>
                                </div>
                            </div>

                            <h3 class="subsection-title">2. Structure de Commission</h3>
                            <p>Ezyli facture une commission sur chaque transaction pour soutenir la maintenance et le développement de la plateforme. La structure de commission est la suivante :</p>

                            <div class="table-container">
                                <table>
                                    <thead>
                                        <tr>
                                            <th>Méthode de Paiement</th>
                                            <th>Structure de Commission</th>
                                            <th>Le Conducteur Reçoit</th>
                                        </tr>
                                    </thead>
                                    <tbody>
                                        <tr>
                                            <td><strong>Paiements ESPÈCES</strong></td>
                                            <td>Pourcentage de commission comme mentionné dans les Conditions d'Utilisation Ezyli appliqué au tarif total</td>
                                            <td>Crédit en EzyCoin pour le montant de la commission + collecte le montant total en espèces du client</td>
                                        </tr>
                                        <tr>
                                            <td><strong>Paiements EzyCoin</strong></td>
                                            <td>Même pourcentage de commission appliqué au tarif total</td>
                                            <td>Tarif total moins la commission directement en EzyCoin dans le portefeuille</td>
                                        </tr>
                                        <tr>
                                            <td><strong>Mobile Money & Autres</strong></td>
                                            <td>Même que les paiements ESPÈCES</td>
                                            <td>Crédit en EzyCoin pour le montant de la commission + collecte le montant total via mobile money</td>
                                        </tr>
                                    </tbody>
                                </table>
                            </div>

                            <div class="example-box">
                                <div class="example-title">Exemples de Commission :</div>
                                <div class="commission-example"><strong>Exemple de Paiement ESPÈCES :</strong>
Tarif total : 1000 XAF | Commission plateforme : 10%
→ Le conducteur doit avoir 100 EzyCoin crédités comme commission
→ Le conducteur collecte 1000 XAF en espèces du client</div>
                                <div class="commission-example"><strong>Exemple de Paiement EzyCoin :</strong>
Tarif total : 1000 XAF | Commission plateforme : 10%
→ Le conducteur reçoit 900 EzyCoin dans son portefeuille</div>
                            </div>

                            <h3 class="subsection-title">3. Affichage des Prix</h3>
                            <p>Pour assurer la transparence, les détails de tarification seront clairement affichés aux conducteurs et aux clients à diverses étapes du processus de demande de service :</p>

                            <h4 class="subsubsection-title">Ce que Voit le Client</h4>
                            <div class="visual-section">
                                <div class="visual-title">Affichage des Prix Client</div>
                                <p>Le client verra toujours seulement <span class="emphasis">le prix total</span> qu'il va payer avant de confirmer la demande de service. Cela peut inclure :</p>
                                <ul>
                                    <li>Le tarif de base calculé basé sur la distance et le temps</li>
                                    <li>Toutes taxes ou frais applicables</li>
                                    <li>La commission de la plateforme (si applicable)</li>
                                    <li>Le montant total final à payer</li>
                                    <li>La commission de flotte (si applicable)</li>
                                </ul>
                            </div>

                            <h4 class="subsubsection-title">Ce que Voit le Conducteur</h4>

                            <div class="visual-section">
                                <div class="visual-title">1. Nouvelle Demande / Demande de Service / Abonnement de Service</div>
                                <p>Lorsqu'un conducteur reçoit une nouvelle demande de service, il verra :</p>
                                <ul>
                                    <li><span class="checkmark">✓</span> Lieux de prise en charge et de dépose</li>
                                    <li><span class="checkmark">✓</span> Type de service</li>
                                    <li><span class="checkmark">✓</span> Distance</li>
                                    <li><span class="checkmark">✓</span> Heure de la journée</li>
                                    <li><span class="crossmark">✗</span> <strong>Le prix ne sera PAS affiché</strong> (il peut être sûr que le prix est dans sa configuration)</li>
                                </ul>
                            </div>

                            <div class="visual-section">
                                <div class="visual-title">2. Déposer le Client</div>
                                <p>À la fin du voyage, le conducteur verra le tarif total calculé par le système, que le client ait payé en espèces ou en EzyCoin. Cela aide le conducteur à ne pas être confus sur le paiement et à savoir que lorsque c'est un paiement en espèces, il devra collecter le tarif total en espèces du client.</p>
                            </div>

                            <div class="visual-section">
                                <div class="visual-title">3. Gains de la Journée</div>
                                <p>À tout moment, dans la page de travail, le conducteur peut voir en haut de l'écran les gains totaux de la journée. Cela inclut :</p>
                                <ul>
                                    <li>Les EzyCoin gagnés des services complétés</li>
                                    <li>La partie de gains lorsque le conducteur est payé en espèces, qui est le tarif total moins la commission collectée en EzyCoin par la plateforme comme crédit dans le portefeuille du conducteur</li>
                                </ul>
                            </div>

                            <div class="visual-section">
                                <div class="visual-title">4. Historique des Gains</div>
                                <p>Dans la page d'historique des gains, le conducteur peut voir une répartition détaillée de tous les services complétés, incluant :</p>
                                <ul>
                                    <li>La date et l'heure du service</li>
                                    <li>Le type de service</li>
                                    <li>Les lieux de prise en charge et de dépose</li>
                                    <li>Le tarif total</li>
                                    <li>Le montant de commission crédité en EzyCoin</li>
                                    <li>Les gains nets après commission</li>
                                    <li>La méthode de paiement utilisée (ESPÈCES, EzyCoin, ou Mobile Money)</li>
                                    <li>La commission de flotte (si applicable)</li>
                                    <li>Tous les frais et charges pertinents</li>
                                </ul>
                                <div class="info-box">
                                    Cela sera disponible comme un rapport que le conducteur peut télécharger en format PDF. Les frais et charges officiels seront disponibles dans les Conditions d'Utilisation Ezyli (disponibles sur le site web Ezyli et dans l'application lors de l'abonnement).
                                </div>
                            </div>
                        `
                    },
                    {
                        title: "Défi du Paiement Cash et Solution Intelligente",
                        content: `
                            <h3 class="subsection-title">Problème Identifié</h3>
                            <p>Avec les <strong>paiements cash</strong>, il y a un risque récurrent qui crée des tensions et des perturbations de service. L'objectif est de <strong>préserver la confidentialité du prix avant la course</strong> pour éviter les biais psychologiques, tout en s'assurant que <strong>les transactions cash se déroulent sans problème</strong>.</p>
                            
                            <div class="warning-box">
                                <strong>Exemple Concret :</strong><br>
                                • Prix du trajet : <strong>300 XAF</strong><br>
                                • Le client paie avec un billet de <strong>500 XAF</strong><br>
                                • Le chauffeur n'a pas 200 XAF en pièces<br><br>
                                
                                <strong>Conséquences :</strong><br>
                                • Tension entre client et chauffeur<br>
                                • Perte de temps ou insatisfaction client<br>
                                • Chauffeur potentiellement obligé de refuser la course s'il savait à l'avance
                            </div>

                            <h3 class="subsection-title">Solution Ezyli - Paiement Cash Intelligent</h3>

                            <h4 class="subsubsection-title">1. Côté Client - Validation Avant Envoi au Chauffeur</h4>
                            
                            <div class="visual-section">
                                <div class="visual-title">Étape 1 : Confirmation de Paiement Exact</div>
                                <div class="commission-example">"Pour une expérience fluide, avez-vous exactement le montant de la course ? 
(Par exemple : 300 XAF exacts, arrondis pour éviter les pièces de 50)"</div>
                                
                                <p><strong>Si le client répond "Oui" :</strong></p>
                                <ul>
                                    <li>On envoie la requête au chauffeur <strong>sans lui afficher le prix</strong></li>
                                    <li>Aucun problème de monnaie ne se posera</li>
                                </ul>
                            </div>

                            <div class="visual-section">
                                <div class="visual-title">Étape 2 : Si le Client Répond "Non"</div>
                                <p>On lui demande gentiment le montant qu'il a sur lui :</p>
                                <div class="commission-example">"D'accord. Quel montant avez-vous pour payer ?"</div>
                                
                                <p>Ensuite, on propose une solution psychologiquement avantageuse :</p>
                                <div class="commission-example">"Si votre chauffeur n'a pas la monnaie exacte, Ezyli peut vous 
rembourser immédiatement la différence en EzyCoin, notre crédit 
utilisable pour vos prochains trajets. C'est simple, sûr, et vous ne perdez rien."

Avantages perçus :
• Pas de conflit avec le chauffeur
• Crédit utilisable immédiatement
• Expérience de transaction fluide</div>
                            </div>

                            <div class="visual-section">
                                <div class="visual-title">Étape 3 : Si le Client Veut Absolument le Rendu en Cash</div>
                                <p>On envoie la requête uniquement à un chauffeur ayant <strong>du crédit EzyCoin suffisant</strong> pour couvrir la différence.</p>
                                <div class="commission-example">"Nouveau client - Poste Centrale → ENSP - Paiement cash - Rendu à prévoir : 200 XAF"

Il peut refuser si impossible pour lui.</div>
                            </div>

                            <h4 class="subsubsection-title">2. Côté Chauffeur - Acceptation et Exécution</h4>
                            
                            <div class="payment-grid">
                                <div class="payment-card">
                                    <h4>Paiement Exact</h4>
                                    <p>Rien à préparer, le chauffeur collecte la somme à l'arrivée.</p>
                                </div>
                                <div class="payment-card">
                                    <h4>Remboursement en EzyCoin</h4>
                                    <p>L'appli transfère automatiquement la différence du compte EzyCoin du chauffeur vers celui du client à la fin du trajet. Le chauffeur garde la totalité du cash reçu.</p>
                                </div>
                                <div class="payment-card">
                                    <h4>Remboursement en Cash</h4>
                                    <p>Le chauffeur sait à l'avance la somme de monnaie à prévoir. Il accepte ou refuse selon ses possibilités.</p>
                                </div>
                            </div>

                            <h3 class="subsection-title">Exemples Concrets</h3>

                            <div class="example-box">
                                <div class="example-title">Cas 1 - Client avec Montant Exact</div>
                                <div class="process-flow">
                                    <ol class="step-list">
                                        <li>Prix calculé : 300 XAF</li>
                                        <li>Client indique "Oui, j'ai exactement 300 XAF"</li>
                                        <li>Requête envoyée au chauffeur, prix non affiché</li>
                                        <li>Arrivée → chauffeur collecte 300 XAF → Fin</li>
                                    </ol>
                                </div>
                            </div>

                            <div class="example-box">
                                <div class="example-title">Cas 2 - Client sans Montant Exact, Accepte EzyCoin</div>
                                <div class="process-flow">
                                    <ol class="step-list">
                                        <li>Prix calculé : 300 XAF. Client a 500 XAF</li>
                                        <li>Client accepte remboursement en EzyCoin</li>
                                        <li>Chauffeur reçoit requête sans montant à rendre</li>
                                        <li>À l'arrivée → chauffeur prend 500 XAF cash</li>
                                        <li>Appli crédite 200 XAF en EzyCoin au client</li>
                                    </ol>
                                </div>
                            </div>

                            <div class="example-box">
                                <div class="example-title">Cas 3 - Client Veut Remboursement Cash</div>
                                <div class="process-flow">
                                    <ol class="step-list">
                                        <li>Prix calculé : 300 XAF. Client a 500 XAF</li>
                                        <li>Client refuse EzyCoin, veut cash</li>
                                        <li>Requête envoyée aux chauffeurs avec info : "Rendu 200 XAF"</li>
                                        <li>Un chauffeur ayant la monnaie accepte</li>
                                        <li>Arrivée → rendu effectué → Fin</li>
                                    </ol>
                                </div>
                            </div>

                            <h3 class="subsection-title">Avantages Concurrentiels</h3>
                            <div class="highlight-box">
                                <strong>Bénéfices par rapport aux Plateformes Traditionnelles (Uber, Bolt, etc.) :</strong><br>
                                • <strong>Prévention Proactive des Problèmes :</strong> Identifie et résout les problèmes de change avant qu'ils ne surviennent<br>
                                • <strong>Confidentialité du Prix Préservée :</strong> Les chauffeurs restent non biaisés lors de l'acceptation du trajet<br>
                                • <strong>Optimisation Psychologique :</strong> L'option EzyCoin présentée comme avantageuse plutôt que comme limitation<br>
                                • <strong>Intégration de l'Économie Numérique :</strong> Le change en EzyCoin crée la fidélité à la plateforme et la croissance de l'écosystème<br>
                                • <strong>Autonomisation du Chauffeur :</strong> Des exigences de change claires aident les chauffeurs à prendre des décisions éclairées<br>
                                • <strong>Élimination des Conflits :</strong> Aucune situation surprise qui nuit à l'expérience utilisateur<br>
                                • <strong>Adaptation au Marché :</strong> Conçu spécifiquement pour les marchés à forte utilisation d'espèces comme le Cameroun
                            </div>
                        `
                    },
                    {
                        title: "Exemples",
                        content: `
                            <p>Voyons ce que sera l'affichage des prix pour un conducteur et un client dans des exemples réels selon la méthode de paiement utilisée.</p>

                            <div class="example-box">
                                <div class="example-title">Exemple 1 : Paiement ESPÈCES pour un Service de Taxi</div>
                                <div class="process-flow">
                                    <strong>Configuration du Scénario :</strong>
                                    <ul>
                                        <li>Un conducteur a déjà configuré les prix et choisit l'examen manuel des demandes clients</li>
                                        <li>Le client demande un service de taxi de Poste Centrale à Polytech</li>
                                        <li>Le système calcule le prix et le client doit payer 400 XAF (inclut tous les frais et charges) et ne peut pas le changer</li>
                                        <li>Le client choisit de payer en ESPÈCES</li>
                                    </ul>
                                    
                                    <strong>Flux de Processus :</strong>
                                    <ol class="step-list">
                                        <li>Le conducteur accepte la demande et dépose le client à Polytech sans voir le prix</li>
                                        <li>À la fin du voyage, le conducteur voit que le tarif total est de 400 XAF</li>
                                        <li>Le conducteur collecte 400 XAF en espèces du client</li>
                                        <li>La plateforme applique une commission de 10% (40 XAF) et crédite le portefeuille du conducteur avec 40 EzyCoin comme commission</li>
                                        <li>Les gains du conducteur pour ce voyage sont de 360 XAF en espèces (400 XAF - 40 XAF commission)</li>
                                        <li>Le conducteur peut voir les détails de ce voyage dans la section historique des gains</li>
                                        <li>Le conducteur peut voir que les gains totaux de la journée sont mis à jour pour refléter ce voyage : plus 360 XAF en espèces</li>
                                    </ol>
                                </div>
                            </div>

                            <div class="example-box">
                                <div class="example-title">Exemple 2 : Paiement EzyCoin pour Service Intercité</div>
                                <div class="process-flow">
                                    <strong>Configuration du Scénario :</strong>
                                    <ul>
                                        <li>Un conducteur a fixé un prix de 3000 XAF pour un service intercité de Douala à Yaoundé</li>
                                        <li>Le client demande le service et le système montre une liste de conducteurs avec leurs prix</li>
                                        <li>Le client choisit le conducteur avec un prix de 3000 XAF et sélectionne de payer avec EzyCoin</li>
                                    </ul>
                                    
                                    <strong>Flux de Processus :</strong>
                                    <ol class="step-list">
                                        <li>Le conducteur voit la demande sans le prix (parce qu'il a déjà fixé les prix) et accepte la demande</li>
                                        <li>À la fin du voyage, le conducteur voit que le tarif total est de 3000 XAF</li>
                                        <li>Le conducteur reçoit 2700 EzyCoin dans son portefeuille après que la plateforme applique une commission de 10% (300 XAF)</li>
                                        <li>Les gains du conducteur pour ce voyage sont de 2700 EzyCoin</li>
                                        <li>Le conducteur peut voir les détails de ce voyage dans la section historique des gains</li>
                                        <li>Le conducteur peut voir que les gains totaux de la journée sont mis à jour pour refléter ce voyage : plus 2700 EzyCoin dans son portefeuille</li>
                                    </ol>
                                </div>
                            </div>
                        `
                    }
                ]
            }
        };

        let currentLanguage = 'en';

        function switchLanguage(lang) {
            currentLanguage = lang;
            
            // Update language buttons
            document.getElementById('btn-en').classList.toggle('active', lang === 'en');
            document.getElementById('btn-fr').classList.toggle('active', lang === 'fr');
            
            // Update content
            const langContent = content[lang];
            document.getElementById('main-title').textContent = langContent.mainTitle;
            document.getElementById('main-subtitle').textContent = langContent.mainSubtitle;
            document.getElementById('main-description').textContent = langContent.mainDescription;
            document.getElementById('footer-title').textContent = langContent.footerTitle;
            document.getElementById('footer-copyright').textContent = langContent.footerCopyright;
            
            // Update main content
            const mainContent = document.getElementById('main-content');
            mainContent.innerHTML = '';
            
            langContent.sections.forEach((section, index) => {
                const sectionDiv = document.createElement('div');
                sectionDiv.className = 'section';
                sectionDiv.innerHTML = `
                    <h2 class="section-title collapse-trigger" onclick="toggleSection(${index})">
                        ${section.title}
                    </h2>
                    <div class="collapsible-content" id="section-${index}">
                        ${section.content}
                    </div>
                `;
                mainContent.appendChild(sectionDiv);
            });
        }

        function toggleSection(sectionIndex) {
            const content = document.getElementById(`section-${sectionIndex}`);
            const trigger = content.previousElementSibling;
            
            content.classList.toggle('collapsed');
            trigger.classList.toggle('collapsed');
        }

        // Initialize page
        document.addEventListener('DOMContentLoaded', function() {
            switchLanguage('en');
        });
    </script>
</body>
</html>

---
layout: default
title: About me
permalink: /about/
---

<div class="hero-section" style="padding: 100px 0; background: var(--background-color); border-bottom: 1px solid var(--border-color); text-align: center;">
    <div class="container">
        <h1 style="font-size: var(--font-size-3xl); letter-spacing: -0.02em; color: var(--text-primary);">About me</h1>
        <p style="color: var(--text-secondary); opacity: 0.7; max-width: 600px; margin: 0 auto; font-weight: 300;">Mechanical engineer passionate about robotics, actuation, and making. Take a look at some of my projects!</p>
    </div>
</div>

<div class="about-content">
    <div class="container">

        <section class="about-section">
            <h2>Hi, I'm Denzel</h2>
            <p>I'm a mechanical engineering senior at Stanford (B.S., expected June 2027) interested in electromechanical actuation, robotic manipulation and dexterous hands, assistive robotics, and the design, analysis, and testing of precision mechanisms.</p>
            <p>I like taking things from sketch to CAD to a working prototype, and I do most of the building myself: CNC milling, manual mill and lathe, welding, casting, sheet metal, and 3D printing.</p>
        </section>

        <section class="about-section">
            <h2>Research and Experience</h2>
            <div class="features-list">
                <div class="feature-item">
                    <h3><i class="fas fa-hand-paper"></i> ARMLab, Stanford</h3>
                    <p><strong>Undergraduate Researcher, Sep 2025 to present.</strong> Designed, fabricated, and assembled an electromagnetic linear actuator for tendon-driven robotic hands, from CAD to a working prototype with PWM force control and PID position control. Now designing a 16-DoF hand to integrate with it.</p>
                </div>

                <div class="feature-item">
                    <h3><i class="fas fa-tshirt"></i> Robotics Startup</h3>
                    <p><strong>Co-Founder and Hardware Lead, Jan 2026 to present.</strong> I own CAD, bill of materials, and fabrication for the test rig behind an automated garment grading and sorting system, including a data collection table with an under-mounted camera.</p>
                </div>

                <div class="feature-item">
                    <h3><i class="fas fa-flask"></i> QMSI, Northeastern University</h3>
                    <p><strong>Research Intern, Jun to Jul 2025.</strong> Designed and prototyped custom laboratory components in SolidWorks and with additive manufacturing, iterating designs from experimental feedback.</p>
                </div>

                <div class="feature-item">
                    <h3><i class="fas fa-laptop"></i> Student Technical Support, Stanford</h3>
                    <p><strong>Sep 2024 to present.</strong> Troubleshooting hardware and software issues across 1,000+ devices.</p>
                </div>
            </div>
        </section>

        <section class="about-section">
            <h2>Skills</h2>
            <p><strong>CAD and analysis:</strong> Fusion 360, SolidWorks, Onshape, engineering drawings, BOMs, FEA, hand calculations.</p>
            <p><strong>Prototyping and fabrication:</strong> manual mill and lathe, CNC milling, welding, casting, sheet metal, 3D printing, hand and power tools.</p>
            <p><strong>Test and validation:</strong> custom test apparatus and fixtures, hardware testing, data analysis, test documentation.</p>
            <p><strong>Electromechanical integration:</strong> motors, encoders, motor drivers, sensors, soldering, wiring.</p>
            <p><strong>Software:</strong> Python, MATLAB, Arduino.</p>
        </section>

        <section class="about-section">
            <h2>Beyond the Lab</h2>
            <p>I'm an Eagle Scout. For my project in November 2022 I led 15+ volunteers through a community service project, coordinating logistics and safety. I also love cooking, which is how the Bench Scraper Board happened.</p>
        </section>

        <section class="about-section">
            <h2>Get in Touch</h2>
            <div class="cta-buttons">
                <a href="mailto:{{ site.email }}" class="btn-primary">
                    <i class="fas fa-envelope"></i> Email me
                </a>
                <a href="https://www.linkedin.com/in/{{ site.linkedin_username }}" class="btn-secondary" target="_blank">
                    <i class="fab fa-linkedin"></i> LinkedIn
                </a>
                <a href="{{ '/projects/' | relative_url }}" class="btn-secondary">
                    <i class="fas fa-eye"></i> View projects
                </a>
            </div>
        </section>

    </div>
</div>

<style>
.about-content {
    padding: var(--spacing-2xl) 0;
}

.about-section {
    margin-bottom: var(--spacing-3xl);
}

.about-section h2 {
    color: var(--text-primary);
    margin-bottom: var(--spacing-lg);
    padding-bottom: var(--spacing-sm);
    border-bottom: 1px solid var(--border-color);
    font-size: var(--font-size-2xl);
    letter-spacing: -0.01em;
}

.features-list {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: var(--spacing-xl);
    margin-top: var(--spacing-lg);
}

.feature-item {
    padding: var(--spacing-lg);
    background-color: var(--surface-color);
    border-radius: var(--radius-sm);
    border: none;
    box-shadow: 0 4px 20px var(--shadow-color);
    transition: transform var(--transition-normal), box-shadow var(--transition-normal);
}

.feature-item:hover {
    transform: translateY(-4px);
    box-shadow: 0 12px 30px var(--shadow-hover);
}

.feature-item h3 {
    display: flex;
    align-items: center;
    gap: var(--spacing-sm);
    color: var(--text-primary);
    margin-bottom: var(--spacing-md);
}

.feature-item h3 i {
    color: var(--primary-color);
    font-size: var(--font-size-lg);
}

.perfect-for-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: var(--spacing-lg);
    margin-top: var(--spacing-lg);
}

.perfect-for-item {
    text-align: center;
    padding: var(--spacing-lg);
    background-color: var(--surface-color);
    border-radius: var(--radius-lg);
    border: 1px solid var(--border-color);
}

.perfect-for-item h4 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
}

.tech-stack {
    display: flex;
    flex-wrap: wrap;
    gap: var(--spacing-lg);
    justify-content: center;
    margin-top: var(--spacing-lg);
}

.tech-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: var(--spacing-sm);
    padding: var(--spacing-lg);
    background-color: var(--surface-color);
    border-radius: var(--radius-lg);
    border: 1px solid var(--border-color);
    min-width: 120px;
}

.tech-item i {
    font-size: var(--font-size-2xl);
    color: var(--accent-color);
}

.tech-item span {
    font-weight: var(--font-weight-medium);
    color: var(--text-primary);
}

.getting-started-steps {
    background-color: var(--surface-color);
    padding: var(--spacing-xl);
    border-radius: var(--radius-lg);
    border: 1px solid var(--border-color);
    margin: var(--spacing-lg) 0;
}

.getting-started-steps li {
    margin-bottom: var(--spacing-md);
    line-height: var(--line-height-relaxed);
}

.cta-buttons {
    display: flex;
    gap: var(--spacing-md);
    justify-content: center;
    flex-wrap: wrap;
    margin-top: var(--spacing-xl);
}

@media (max-width: 640px) {
    .features-list {
        grid-template-columns: 1fr;
    }
    
    .perfect-for-grid {
        grid-template-columns: 1fr;
    }
    
    .tech-stack {
        justify-content: center;
    }
    
    .cta-buttons {
        flex-direction: column;
        align-items: center;
    }
}
</style>

<h2>Table of Contents</h2>
<ul>
    <li><strong>Getting Started</strong>
        <ul>
            <li>Introduction to Mongo-Migrate</li>
            <li>Installation</li>
            <li>Basic Usage</li>
        </ul>
    </li>
    <li><strong>Configuration</strong>
        <ul>
            <li>Setting Up the Configuration File</li>
            <li>Customizing the Migrations Directory</li>
        </ul>
    </li>
    <li><strong>Working with Migrations</strong>
        <ul>
            <li>Creating a Migration</li>
            <li>Applying Migrations</li>
            <li>Rolling Back Migrations</li>
            <li>Viewing Migration History</li>
        </ul>
    </li>
    <li><strong>Advanced Features</strong>
        <ul>
            <li>Targeted Migrations</li>
            <li>Handling Migration Conflicts</li>
            <li>Debugging Migration Issues</li>
        </ul>
    </li>
    <li><strong>Contributing</strong>
        <ul>
            <li>How to Contribute</li>
            <li>Reporting Issues</li>
            <li>Security Policy</li>
        </ul>
    </li>
    <li><strong>FAQ</strong>
        <ul>
            <li>Frequently Asked Questions</li>
        </ul>
    </li>
</ul>

<h2>Introduction to Mongo-Migrate</h2>
<p>Mongo-Migrate is a lightweight migration tool for MongoDB, designed to help developers manage database schema changes in a structured and version-controlled way. With Mongo-Migrate, you can easily apply, rollback, and track database migrations in your MongoDB project.</p>

<h2>Installation</h2>
<p>To install Mongo-Migrate, simply use pip:</p>
<pre><code>pip install mongrate</code></pre>
<p>For more details, visit the Installation Guide.</p>

<h2>Basic Usage</h2>
<p>Once installed, initialize the migration system with:</p>
<pre><code>mongrate init</code></pre>
<p>To create a new migration:</p>
<pre><code>mongrate create &lt;migration_name&gt;</code></pre>
<p>For applying migrations:</p>
<pre><code>mongrate upgrade all</code></pre>
<p>To learn more, check out the Basic Usage Guide.</p>

<h2>Contributing</h2>
<p>We welcome contributions to Mongo-Migrate! Whether you’re fixing bugs, adding features, or improving documentation, we’d love your help. Please read the Contribution Guidelines for more information.</p>

<h2>Security Policy</h2>
<p>For details about supported versions and how to report vulnerabilities, see the Security Policy.</p>
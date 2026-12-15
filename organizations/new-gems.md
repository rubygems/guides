---
url: /organizations/new-gems
title: Pushing New Gems to Organizations
layout: default
previous: /organizations/transferring-gems
next: /removing-a-published-gem
---

<div class="beta-banner">
  <span class="beta-banner__icon">⚠️</span>
  <strong class="beta-banner__title">Private Beta:</strong>
  <span class="beta-banner__text">Organizations are currently in limited private beta testing. If you're interested in joining the beta program, please contact <a href="mailto:support@rubygems.org">support@rubygems.org</a>.</span>
</div>

This guide covers how to create new gems with Organization ownership

# Before you Push

### Requirements

To create a new gem for an Organization, you need:
- **Admin or Owner role** in the target organization with confirmed membership
- **MFA enabled** on your account

## How To:

Update the metadata within the gemspec to include a key `rubygems_organization`
set to the organization's handle value.

```
# my_gem.gemspec
...
Gem::Specification.new do |gemspec|
  gemspec.metadata = {
    ...
    'rubygems_mfa_required' => 'true',
    'rubygems_organization' => '<ORGANIZATION_HANDLE>'
  }
...
end
```

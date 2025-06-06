"On-prem" is in quotes because I used a free Oracle Cloud instance for this. This assumes you're not running all of this on a virtualization platform such as Proxmox, but at some point I might want to add support for this.

Also see: [Amazon's CodeDeploy user guide](https://docs.aws.amazon.com/codedeploy/latest/userguide/register-on-premises-instance-iam-session-arn.html).

# Prerequisites

- Install the AWS CLI (see [Amazon's instructions](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html#getting-started-install-instructions))
- Install the CodeDeploy agent ([instructions](https://docs.aws.amazon.com/codedeploy/latest/userguide/codedeploy-agent-operations-install-ubuntu.html))
- Install the CodeDeploy session helper (`sudo gem install aws-codedeploy-session-helper`)
- Install Docker and authentication packages ([Ubuntu Docker tutorial](https://docs.docker.com/engine/install/ubuntu/), `sudo apt install pass`)

# Refreshing temporary credentials

Also see: the [Amazon documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_use-resources.html#using-temp-creds-sdk-cli).

1. Create a script, save it as `~/codedeploy/get_credentials`, and make it executable:

```sh
#!/bin/bash

REGION=us-east-1
ROLE_ARN=...
FILE=/home/user/codedeploy/temporary-credentials

/usr/local/bin/get_sts_creds --region $REGION --role-arn $ROLE_ARN --file $FILE
```
where the ARN is in IAM > Roles > `CodeDeployInstanceRole` or whatever you chose to name it.

2. Add this to `crontab -e`: 

```sh
0,15,30,45 * * * * /home/user/codedeploy/get_credentials
```

# CodeDeploy setup

3. Run the script made in Step 1, and add `--print-session-arn` to it. Make sure you have the ARN copied.
4. Make/edit `/etc/codedeploy-agent/conf/codedeploy.onpremises.yml`:

```yml
---
iam_session_arn: <ARN from Step 3>
aws_credentials_file: /home/user/codedeploy/temporary-credentials
region: us-east-1
```
5. Run this on a computer with AWS PowerUser permissions (this could be your home computer): `aws deploy register-on-premises-instance --instance-name=<INSTANCE> --iam-session-arn=<ARN from Step 3>`
6. Add this to the end of `/etc/codedeploy-agent/conf/codedeployagent.yml`:

```yml
:deploy_control_endpoint: 'https://codedeploy-commands.us-east-1.amazonaws.com'
```

# Docker setup

See: [this article](https://medium.com/@erwan_84334/secure-your-docker-login-credentials-with-docker-credential-helpers-and-pass-e7a800669e5a)

You can automatically authenticate using `pass`. Do these steps as the user instead of root. ~~Or do it as root as well? I'm pretty sure I just do it as the user, I'll need to doublecheck...~~

7. Create a GPG key: `gpg --gen-key`. Save the passphrase somewhere.
8. Get the key's public ID: `gpg -k`. The output might look like this, you'll want the long hexadecimal string:

```
/home/user/.gnupg/pubring.kbx
-------------------------------
pub   ed25519 2025-01-01 [SC] [expires: 2028-01-01]
      34FEAAC410B2CBEDD6178D7E8CEFBA870977E6BA
uid           [ultimate] First Last <email@address.com>
sub   cv25519 2025-01-01 [E] [expires: 2028-01-01]
```

None of these are real credentials, I randomly generated a hex string for demonstration purposes.

9. With the public ID, initialize `pass`: `pass init 34FEAAC410B2CBEDD6178D7E8CEFBA870977E6BA`
10. Update/create `/home/user/.docker/config.json`:

```json
{
    "credsStore": "pass"
}
```

11. Add this to `crontab -e` as well: `
```sh
docker system prune --force --filter "until=24h"
```
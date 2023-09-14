# Secrets in 12-factor app

## Tools

### Encryption library


#### Age
[age](https://github.com/FiloSottile/age) (italian for needle, needle to unlock a lock):
- small explicit keys;
- no config options;
- UNIX-style composability.

```shell
# Generate a key
age-keygen
# public key: age1xjyn7et9u9gkud96pxr8j8h3jdjmq9qtj9m3rw2ay0u20e22vfrqpne0vy
# AGE-SECRET-KEY-1D35WNN7DP0GMVF4HF0TPWC9UN7VWK0NWKVQUQM7RWCYS4QV50GYSFC7JJQ

# Encrypt the input to the output
age --encrypt

# Decrypt the input to the output
age --decrypt
```


### Secret management

#### Vault

#### hashicorp vault
CLI
https://developer.hashicorp.com/vault/downloads
vault --version

##### ansible-vault
ansible-vault view -vvvvvv my-vault.yml

#### SOPS
[sops](https://github.com/mozilla/sops) (short for `Secrets OPerationS`) is an editor of encrypted files.

Encrypts with
- AWS KMS;
- GCP KMS;
- Azure Key Vault;
- age;
- PGP.

Stores in:
- BINARY;
- YAML;
- JSON;
- ENV.

$SOPS_AGE_KEY_FILE

```shell
# encrypt a file and output the result to stdout
sops --encrypt

# encrypt a file with age
export SOPS_AGE_KEY_FILE=/some-folder/private.agekey
sops --encrypt --age plain-text.env > encrypted.env

# decrypt a file and output the result to stdout
sops --decrypt

# encrypt a file with age
export SOPS_AGE_KEY_FILE=/some-folder/private.agekey
sops --decrypt --age encrypted.env > plain-text.env
```



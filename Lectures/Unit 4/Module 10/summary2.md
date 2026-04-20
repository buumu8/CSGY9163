Module 2 Summary: Sealed Secrets & Security Hardening

1. The Core Problem: "Secret Sprawl"
   Initially, sensitive values like the SECRET_KEY and MYSQL_PASSWORD were either hardcoded in settings.py or stored in plain-text Kubernetes YAML files. If these files were pushed to GitHub, the application would be compromised.

2. The Solution: Asymmetric Encryption
   We implemented Kubernetes Sealed Secrets. This allows us to encrypt secrets using a cluster-specific public key. The resulting file (module2.yaml) is safe to store in Git because only the Sealed Secrets Controller inside your specific Minikube cluster holds the private key required to decrypt it.

3. Steps Taken & Changes Made
   A. Application Logic (GiftcardSite/settings.py)
   Database Config: Refactored the DATABASES dictionary to pull the password from the environment:
   'PASSWORD': os.environ.get('MYSQL_PASSWORD').

Security Key: Continued using os.environ.get('SECRET_KEY') to ensure no cryptographic keys are hardcoded.

B. Infrastructure Updates (Kubernetes YAMLs)
Django Deployment: Updated django-deploy.yaml to include valueFrom: secretKeyRef for both SECRET_KEY and MYSQL_PASSWORD.

Database Deployment: Created db/k8/db-deploy.yaml to manage the MariaDB/MySQL container, ensuring it uses the same MYSQL_PASSWORD secret for the root account.

C. Secret Generation (module2.yaml)
Created a local, temporary Secret containing both required keys.

Used the kubeseal CLI to transform that temporary secret into the encrypted module2.yaml.

Applied module2.yaml to the cluster, which automatically generated a standard K8s Secret named django-secrets.

D. CI/CD & Git Maintenance
Docker Hub Integration: Configured GitHub Actions with a Personal Access Token (PAT) to bypass MFA and allow automated image pushes.

History Cleaning: Performed a Git history purge using filter-branch and force-push to remove accidental commits of large kubeseal binaries, keeping the repository lightweight.

4. Steps to Reproduce (Verification)
   Step 1: Environment Check
   Ensure the Sealed Secrets controller is running in your cluster:
   kubectl get pods -n kube-system -l app.kubernetes.io/name=sealed-secrets

Step 2: Deploy the Encrypted Secret
Apply the sealed secret file included in the repository:
kubectl apply -f module2.yaml

Step 3: Deploy the Tiers
Apply the database and application manifests:

Bash
kubectl apply -f db/k8/
kubectl apply -f GiftcardSite/k8/
kubectl apply -f proxy/k8/
Step 4: Confirm Decryption
Verify that the controller successfully decrypted the file into a standard Secret:
kubectl get secret django-secrets -o jsonpath='{.data}'

Step 5: Final Validation
Check that the Django Pod has successfully "inhaled" both variables:
kubectl exec -it <django-pod-name> -- printenv | grep -E "SECRET_KEY|MYSQL_PASSWORD"

5. Troubleshooting Log
   Command Not Found: Resolved by manually installing the kubeseal binary to /usr/local/bin.

No Route to Host: Fixed by restarting Minikube and updating the context to refresh IP routing.

Incomplete Secret: Re-sealed the secret to ensure it contained a "bundle" of both keys rather than just one.

Git Push Denied: Cleared large binaries from Git tracking and utilized a force-push to repair the remote repository history.

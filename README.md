export GH_REPO="your-org/onehealth-oh-nos"
export GIT_REMOTE_URL="https://github.com/${GH_REPO}.git"
export WAVE_TARGET="wave2a-nmb"
export WAVE2_STATUS_URL="https://status.wave2.onehealth.example.za"
export LAST_KNOWN_GOOD_TAG="ghcr.io/${GH_REPO}@sha256:<baseline-digest>"

gh auth status
bash scripts/deploy/auto_connect_and_deploy.sh
gh run watch --repo "$GH_REPO"

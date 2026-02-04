
#  https://www.google.com/search?q=Troubleshooting

### Error: `FileNotFoundError: [Errno 2] No such file or directory: 'svm_sentiment_svm_model.pkl'`

This typically occurs in the CI/CD pipeline if the model file is not correctly tracked or located.

**Solutions:**

1. **Check Pathing:** Ensure the script points to `models/svm_sentiment_svm_model.pkl` if the file is inside a folder.
2. **Verify Git LFS:** If using LFS, ensure your workflow file includes `lfs: true` in the checkout step:
```yaml
- uses: actions/checkout@v4
  with:
    lfs: true

```


3. **Case Sensitivity:** Confirm the filename casing matches exactly between your code and the file system.

---

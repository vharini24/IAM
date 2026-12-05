# EXPERIMENT NO. 6 – LOGIN INTO AWS AND IMPLEMENT IDENTITY MANAGEMENT USING AMAZON IAM

## Aim

To create and configure IAM users and groups in AWS, assign permissions using IAM policies, enable console access, and verify role-based access to Amazon S3.

## Requirements

- AWS Account
- Internet Connection
- Web Browser
- Amazon S3 Bucket

---

## Procedure

### Step 1: Login to AWS Management Console

1. Open a web browser.
2. Visit the [AWS Management Console](https://aws.amazon.com/console/).
3. Sign in using AWS account credentials.
4. Search for **IAM** using the AWS search bar.
5. Open **IAM (Identity and Access Management)**.

### Step 2: Create an IAM Group

1. In the IAM dashboard, select **User groups**.
2. Click **Create group**.
3. Enter the group name:

   `cloudSecurity_2026`

4. Do not add users at this stage.
5. Click **Create user group**.

The IAM group is now created successfully.

### Step 3: Attach an IAM Policy to the Group

1. Open the `cloudSecurity_2026` group.
2. Select the **Permissions** tab.
3. Click **Add permissions**.
4. Select **Attach policies directly**.
5. Search for `AmazonS3ReadOnlyAccess`.
6. Select the policy checkbox.
7. Click **Next** and then **Add permissions**.

The group now has read-only access to Amazon S3.

### Step 4: Create an IAM User

1. From the IAM navigation menu, select **Users**.
2. Click **Create user**.
3. Enter the username:

   `student01`

4. Click **Next**.

### Step 5: Add the User to the IAM Group

1. On the Permissions page, select **Add user to group**.
2. Select `cloudSecurity_2026`.
3. Click **Next**.
4. Review the configuration.
5. Click **Create user**.

The user is now a member of the IAM group.

### Step 6: Verify User Permissions

1. Open **IAM → Users**.
2. Click `student01`.
3. Open the **Permissions** tab.
4. Verify that `AmazonS3ReadOnlyAccess` is displayed.
5. Check the **Attached via** column.
6. Verify that the policy is attached through `cloudSecurity_2026`.

**Permission Hierarchy:**

```text
student01
    |
    v
cloudSecurity_2026
    |
    v
AmazonS3ReadOnlyAccess
    |
    v
Amazon S3 Read-only Access
```

### Step 7: Enable Console Access

1. Open **IAM → Users → student01**.
2. Select **Security credentials**.
3. Locate **AWS Management Console access**.
4. Enable console access.
5. Create a console password.
6. Complete the configuration.

**Note:** Do not share the password with other users.

### Step 8: Obtain the AWS Account ID

1. The AWS account ID is a 12-digit number.
2. It can be found in the AWS account information.
3. Use your own AWS account ID for IAM user login.

### Step 9: Login as the IAM User

1. Sign out from the current administrator/root session.
2. Open a new browser window or Incognito/Private window.
3. Open the AWS sign-in page.
4. Select **IAM user** login.
5. Enter your AWS account ID.
6. Enter the username `student01`.
7. Enter the password created earlier.
8. Click **Sign in**.

The AWS Management Console should now open under the IAM user `student01`.

### Step 10: Verify Amazon S3 Access

1. After logging in as `student01`, search for **S3**.
2. Open **Amazon S3**.
3. Select **General purpose buckets**.
4. Verify that the previously created S3 bucket is visible.
5. Open the bucket.
6. Verify that the user can view the bucket and its objects.

This confirms that the IAM policy provides S3 read access.

### Step 11: Verify Least-Privilege Access

The user `student01` has been assigned the `AmazonS3ReadOnlyAccess` policy.

Therefore, the user should have read access but should not have permission to perform S3 write or delete operations.

1. Open the S3 bucket as `student01`.
2. Observe the available operations.
3. Do not delete any existing object.
4. If testing an upload operation, use a temporary test file.
5. Verify the permission response when AWS attempts the operation.
6. A read-only user should receive an **Access Denied** response for unauthorized write or delete operations.

**Important:** The S3 console may display an Upload button even when the user does not have permission to complete the upload.

---

## Screenshots

### 1. IAM Group and Policy Configuration

<img width="1521" height="722" alt="image" src="https://github.com/user-attachments/assets/799377e3-dd3c-4ef5-a993-85776b86677e" />


### 2. IAM User Permissions

<img width="1502" height="721" alt="image" src="https://github.com/user-attachments/assets/ab6b7e75-aaa1-4dad-a355-6f190fe3144c" />


### 3. Amazon S3 Access Verification

<img width="1530" height="676" alt="image" src="https://github.com/user-attachments/assets/2bb57f44-202f-42ca-b117-d95b57408a6d" />


<img width="1529" height="660" alt="image" src="https://github.com/user-attachments/assets/bba87dfa-deae-4439-bc30-8f81a349f9bb" />

---

## Expected Result

The IAM group `cloudSecurity_2026` is successfully created and assigned the `AmazonS3ReadOnlyAccess` policy. The IAM user `student01` is successfully created, added to the group, and provided with AWS Management Console access.

The user can log in to AWS and access the assigned S3 resources according to the permissions inherited from the group.

## Result

Thus, Identity and Access Management (IAM) was successfully implemented in AWS by creating an IAM group, assigning an S3 read-only policy, creating an IAM user, enabling console access, and verifying permission-based access to Amazon S3.

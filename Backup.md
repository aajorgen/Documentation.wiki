## TSM backup troubleshooting steps

Verify if the TSM service are running correctly

Restart relevant Writer services - Such as:
* Cryptographic Services
* Volume Shadow Copy
* WMI
and at last after restarting above services TSM Scheduler service should be restarted.

If still fails, please send relevant error logs for TSM back to ITR.
   The file is named dsmerror.log/dsmsched.log and is normally located in C:\Program Files\Tivoli\TSM\baclient\
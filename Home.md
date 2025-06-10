https://cloud.ibm.com/docs/openshift?topic=openshift-access_cluster
https://cloud.ibm.com/docs/ContinuousDelivery?topic=ContinuousDelivery-troubleshoot-delivery-pipeline

# Set env vars $IBMCLOUD_API_KEY, $REGION, $RESOURCE_GROUP, $CLUSTER_NAME securely in the pipeline settings
ibmcloud login --apikey "${IBMCLOUD_API_KEY}" -r "${REGION}" -g "${RESOURCE_GROUP}"
ibmcloud oc cluster config --cluster "${CLUSTER_NAME}" --endpoint private
oc login -u apikey -p "${IBMCLOUD_API_KEY}"
oc project myproject   # switch to target namespace
oc apply -f deploy.yaml
# or: helm upgrade --install myapp ./chart --namespace myproject

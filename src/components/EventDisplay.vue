<script setup>
function submitForm() {
  const formData = {
    participantName: participantName.value,
    studentID: studentID.value,
    email: email.value,
    event: event.value,
    attendanceType: attendanceType.value,
    confirmation: confirmation.value,
    purpose: purpose.value,
  };

  emit('submitted', formData);

  participantName.value = '';
  studentID.value = '';
  email.value = '';
  event.value = '';
  attendanceType.value = '';
  confirmation.value = false;
  purpose.value = '';
}
</script>
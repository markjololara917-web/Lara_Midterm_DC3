<script setup>
import { ref } from 'vue';

const emit = defineEmits(['submitted']);

const participantName = ref('');
const studentID = ref('');
const email = ref('');
const event = ref('');
const attendanceType = ref('');
const confirmation = ref(false);
const purpose = ref('');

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

<template>
  <form @submit.prevent="submitForm">
    <select dropdown v-model="event">
      <option value="">Select Event</option>
      <option value="Intramurals">Intramurals</option>
      <option value="Event 2">Event 2</option>
    </select>

    <input type="text" v-model="participantName" placeholder="Participant Name" />
    <input type="text" v-model="studentID" placeholder="Student ID" />
    <input type="email" v-model="email" placeholder="Email" />

    <div>
      <input type="radio" value="Intramurals" v-model="attendanceType" />
      <label>Intramurals</label>
      <input type="radio" value="Type 2" v-model="attendanceType" />
      <label>Type 2</label>
    </div>

    <div>
      <input type="checkbox" v-model="confirmation" />
      <label>Confirmation</label>
    </div>

    <textarea v-model="purpose" placeholder="Purpose"></textarea>
    <button type="submit">Submit</button>
  </form>
</template>
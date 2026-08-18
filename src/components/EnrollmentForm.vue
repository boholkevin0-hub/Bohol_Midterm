<script setup>
import { ref } from 'vue'

const field = ref('');
const studentName = ref('');
const studentId = ref('');
const email = ref('');
const course = ref('');
const yearlevel = ref('');
const Enrollmentconfirmation = ref(''); 
const reasonforenrollment = ref('');

const submitForm = () => {
}
</script>
<template>
    <h1>Enrollment Form</h1>

    <form @submit.prevent="submitForm">
        <input v-model="field" type="hidden" name="field" value="Form Element">
        <input v-model="studentName" type="text" name="studentName" placeholder="Student Name">
        <input v-model="studentId" type="text" name="studentId" placeholder="Student ID">
        <input v-model="email" type="email" name="email" placeholder="Email">
        <select v-model="course" name="course">
            <option value="">Select Course</option>
            <option value="BSIT">BSIT</option>
            <option value="BSCS">BSCS</option>
            <option value="BSIS">BSIS</option>
        </select>
        <div>
            <label>
                <input v-model="yearlevel" type="radio" name="yearlevel" value="1st Year"> 1st Year
            </label>
            <label>
                <input v-model="yearlevel" type="radio" name="yearlevel" value="2nd Year"> 2nd Year
            </label>
            <label> 
                <input v-model="yearlevel" type="radio" name="yearlevel" value="3rd Year"> 3rd Year
            </label>
            <label>
                <input v-model="yearlevel" type="radio" name="yearlevel" value="4th Year"> 4th Year
            </label>
        </div>
        <label>
            <input v-model="Enrollmentconfirmation" type="checkbox" name="Enrollmentconfirmation"> I confirm that I want to enroll in this course.
        </label>
        <textarea v-model="reasonforenrollment" name="reasonforenrollment" placeholder  ="Reason for Enrollment"></textarea>
        <button type="submit">Submit</button>
    </form>

    <h3>Field: {{ field }}</h3>
    <h3>Student Name: {{ studentName }}</h3>
    <h3>Student ID: {{ studentId }}</h3>
    <h3>Email: {{ email }}</h3>
    <h3>Course: {{ course }}</h3>
    <h3>Year Level: {{ yearlevel }}</h3>
    <h3>Enrollment Confirmation: {{ Enrollmentconfirmation }}</h3>
    <h3>Reason for Enrollment: {{ reasonforenrollment }}</h3>
</template>
       
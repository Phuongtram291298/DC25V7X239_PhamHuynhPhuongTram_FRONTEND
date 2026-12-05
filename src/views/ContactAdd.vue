<template>
    <div class="page">
        <h4>Thêm Liên hệ mới</h4>
        <ContactForm :contact="contact" @submit:contact="createContact" />
        <p>{{ message }}</p>
    </div>
</template>

<script>
import ContactForm from "@/components/ContactForm.vue";
import ContactService from "@/services/contact.service";

export default {
    components: {
        ContactForm,
    },
    data() {
        return {
            // Đối tượng contact rỗng (chưa có _id) => ContactForm ở chế độ thêm mới
            contact: {
                name: "",
                email: "",
                address: "",
                phone: "",
                favorite: false,
            },
            message: "",
        };
    },
    methods: {
        async createContact(data) {
            try {
                await ContactService.create(data);
                alert("Liên hệ được thêm mới thành công.");
                this.$router.push({ name: "contactbook" });
            } catch (error) {
                console.log(error);
                this.message = "Thêm liên hệ thất bại, vui lòng thử lại.";
            }
        },
    },
};
</script>

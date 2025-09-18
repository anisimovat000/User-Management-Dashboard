<script setup lang="ts">
    import { reactive, onMounted, computed } from "vue";
    import { useUsers } from "../mocks/useUsers";
    const { users, loading, error, fetchUsers, deleteUser } = useUsers();
    import { toast } from "vue3-toastify";
    import "vue3-toastify/dist/index.css";

    onMounted(() => {
        fetchUsers();
    });

    interface Filters {
        name: string;
        email: string;
        status: 'all' | 'active' | 'inactive';
    }

    const filters = reactive<Filters>({
        name: '',
        email: '',
        status: 'all'
    });

    const filteredUsers = computed(() => {
        return users.value.filter(user => {
            const matchName = user.name.toLowerCase().includes(filters.name.toLowerCase());
            const matchEmail = user.email.toLowerCase().includes(filters.email.toLowerCase());
            const matchStatus =
                filters.status === "all" ? true : user.status === filters.status;

            return matchName && matchEmail && matchStatus;
        });
    });

    const confirmDelete = async (id: number, name: string) => {
        if (confirm(`Are you sure you want to delete user "${name}"?`)) {
            try {
                await deleteUser(id);
                toast.success(`User "${name}" deleted successfully`);
            } catch (err) {
                toast.error("Failed to delete user");
            }
        }
    };
</script>

<template>
    <section class="users">
        <h1>User Management Dashboard</h1>
        <div v-if="loading">
            <div colspan="4">Loading...</div>
        </div>
        <table v-else>
            <thead>
            <th>Name</th>
            <th>Email</th>
            <th>Status</th>
            <th>Actions</th>
            </thead>
            <tr>
                <td>
                    <input type="text" v-model="filters.name" class="form-element">
                </td>
                <td>
                    <input type="text" v-model="filters.email" class="form-element">
                </td>
                <td>
                    <select name="" id="" v-model="filters.status" class="form-element">
                        <option value="all">All</option>
                        <option value="active">Active</option>
                        <option value="inactive">Inactive</option>
                    </select>
                </td>
                <td></td>
            </tr>
            <tr v-for="user in filteredUsers">
                <td>{{ user.name }}</td>
                <td>{{ user.email }}</td>
                <td>
                    <div :class="[user.status, 'status-marker']"></div>
                </td>
                <td>
                    <div @click="confirmDelete(user.id, user.name)" class="btn">Delete</div>
                </td>
            </tr>
            <tr v-if="error">
                <td colspan="4" class="error">{{ error }}</td>
            </tr>

            <tr v-if="!loading && !error && filteredUsers.length === 0">
                <td colspan="4">No users found</td>
            </tr>
        </table>
    </section>
</template>

<style scoped type="scss">
    .users {
        display: flex;
        flex-direction: column;
        align-items: center;

        table {
            border-collapse: collapse;

            & tr:nth-child(2n) {
                background: rgba(150, 150, 150, 0.2);
            }
        }
        th, td,
        .form-element {
            padding: 10px;
        }
        .error {
            color: red;
        }
        .btn {
            cursor: pointer;
            background: orange;
            color: #fff;
            border-radius: 4px;
            border-color: orange;
            padding: 5px 10px;
        }
        .status-marker {
            border-radius: 50%;
            width: 20px;
            height: 20px;
            margin: 0 auto;

            &.active {
                background: green;
            }
            &.inactive {
                background: red;
            }
        }
    }
</style>